# Nudge — Architecture

## Overview

Nudge is a macOS app that observes your screen activity, runs local AI to understand what you're doing, and proactively suggests useful or fun things via native notifications. The core principle: **the user never has to ask for anything**.

---

## High-Level Architecture

```
┌──────────────────────────────────────────────────────┐
│                Mac App (Swift / SwiftUI)              │
│                                                      │
│  ┌──────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │ Screen       │  │ Notification│  │ Nudge UI    │  │
│  │ Capture      │  │ Manager     │  │ (SwiftUI)   │  │
│  │ Engine       │  │             │  │             │  │
│  └──────┬───────┘  └──────▲──────┘  └──────▲──────┘  │
│         │                 │               │          │
│         │ screenshots     │ nudge         │ display  │
│         │ (every 15s)     │ payload       │ detail   │
│         │                 │               │          │
│  ┌──────▼─────────────────┴───────────────┴───────┐  │
│  │              Nudge Coordinator                  │  │
│  │  - Receives VLM descriptions                   │  │
│  │  - Accumulates context window (last 5 min)     │  │
│  │  - Decides when to nudge (rate limiting)        │  │
│  │  - Manages feedback loop                        │  │
│  │  - Sends nudge payload to UI + notification     │  │
│  └──────────────────┬─────────────────────────────┘  │
│                     │                                │
│                     │ screenshots via local socket    │
│                     │ (no file system access)         │
│                     │                                │
└─────────────────────┼────────────────────────────────┘
                      │
          ════════════╪════════════  isolation boundary
                      │
┌─────────────────────▼────────────────────────────────┐
│            Sandboxed AI Container                     │
│       (Docker / Apple Virtualization.framework)       │
│                                                      │
│  ┌─────────────────────────────────────────────────┐  │
│  │  Screenshot Receiver (local socket server)      │  │
│  └──────────┬──────────────────────────────────────┘  │
│             │                                        │
│  ┌──────────▼──────────────────────────────────────┐  │
│  │  Vision Model (VLM)                             │  │
│  │  e.g. Moondream 2B / PaliGemma / Florence-2    │  │
│  │                                                 │  │
│  │  Input: screenshot image                        │  │
│  │  Output: text description of what user is doing │  │
│  └──────────┬──────────────────────────────────────┘  │
│             │                                        │
│  ┌──────────▼──────────────────────────────────────┐  │
│  │  Context Accumulator                            │  │
│  │  - Rolling buffer of last N descriptions        │  │
│  │  - Deduplicates ("still on same page")          │  │
│  │  - Detects activity transitions                 │  │
│  └──────────┬──────────────────────────────────────┘  │
│             │                                        │
│  ┌──────────▼──────────────────────────────────────┐  │
│  │  Language Model (LLM)                           │  │
│  │  e.g. Llama 3.2 1B / Phi-3 Mini                │  │
│  │                                                 │  │
│  │  Input: accumulated context + user preferences  │  │
│  │  Output: nudge suggestion (or "nothing useful") │  │
│  └──────────┬──────────────────────────────────────┘  │
│             │                                        │
│  ┌──────────▼──────────────────────────────────────┐  │
│  │  Web Lookup (optional, for enrichment)          │  │
│  │  - Simple HTTP requests to public sites         │  │
│  │  - Price checks, flight data, fun facts         │  │
│  │  - Container HAS internet access                │  │
│  │  - Container does NOT have file system access   │  │
│  └─────────────────────────────────────────────────┘  │
│                                                      │
│  Key: this container can access the internet but     │
│  CANNOT access the user's local files, apps, or      │
│  any data beyond the screenshots it receives.        │
└──────────────────────────────────────────────────────┘
```

---

## Component Details

### 1. Screen Capture Engine

**Technology:** macOS ScreenCaptureKit (`SCScreenshotManager`)

**Behavior:**
- Captures a screenshot every 15 seconds (configurable)
- Uses `CGWindowListCreateImage` for efficiency
- Automatically pauses when:
  - User enables "Pause" in the app
  - Battery is below 20%
  - System is under heavy load
  - Quiet hours are active (default: 10 PM – 8 AM)
- Sends raw image data to the sandboxed container via a local Unix socket
- **Does NOT save screenshots to disk** — they exist in memory only, passed to the container, then discarded

### 2. Sandboxed AI Container

**Technology:** Apple Virtualization.framework (preferred) or Docker

**Why a separate container?**
- The AI model CAN access the internet (for price lookups, web enrichment)
- The AI model CANNOT access local files, apps, keychain, or anything on the Mac
- This separation lets us offer web-powered features while keeping the privacy story strong
- The pitch: "The AI sees your screen and can check the web, but it's sandboxed — it can't access your files"

**Apple Virtualization.framework vs Docker:**

| | Apple Virtualization | Docker |
|---|---|---|
| Weight | ~200 MB | ~2 GB (Docker Desktop) |
| Startup | 2-3 seconds | 10-30 seconds |
| Apple Silicon | Native, fast | Rosetta for some images |
| User install | Nothing extra | Requires Docker Desktop |
| Recommendation | **Preferred for v1** | Fallback option |

**Container contents:**
- Lightweight Linux image (Alpine or similar)
- MLX runtime (for Apple Silicon acceleration)
- VLM model weights (~1.2 GB)
- LLM model weights (~700 MB)
- Local socket server (receives screenshots)
- HTTP client (for web lookups)

### 3. Vision Model (VLM)

**Purpose:** Convert screenshots into text descriptions of what the user is doing.

**Model options (ranked by preference):**

| Model | Size | Speed on M-series | Quality |
|---|---|---|---|
| Moondream 2B | 1.2 GB | ~1.5s/image | Good for screen understanding |
| PaliGemma 3B | 1.8 GB | ~2.5s/image | Better accuracy, heavier |
| Florence-2 Base | 0.5 GB | ~0.8s/image | Fastest, less detailed |

**Example input/output:**
```
Input:  [screenshot of user browsing Amazon, looking at Reese's Eggs]
Output: "User is on amazon.com viewing a product page for Reese's Peanut
        Butter Eggs, 9.5oz bag, priced at $5.49. They appear to be
        shopping for Easter candy."
```

### 4. Context Accumulator

**Purpose:** Build a rolling understanding of what the user has been doing over the last few minutes.

**Behavior:**
- Maintains a buffer of the last 20 VLM descriptions (~5 minutes at 15s intervals)
- Deduplicates sequential identical activities ("still on the same Amazon page")
- Detects activity transitions ("user switched from Amazon to Walmart")
- Compresses older context into summaries to save tokens

**Example accumulated context:**
```
[3:38 PM] User browsing walmart.com, searching for "reese's eggs"
[3:39 PM] User viewing Reese's Eggs product page on walmart.com, $3.98
[3:40 PM] User switched to amazon.com
[3:41 PM] User viewing Reese's Eggs on amazon.com, $5.49
→ PATTERN DETECTED: User is comparing prices for Reese's Eggs across stores
```

### 5. Language Model (LLM)

**Purpose:** Given accumulated context, decide whether to nudge and generate the nudge content.

**Model options:**

| Model | Size | Speed | Quality |
|---|---|---|---|
| Llama 3.2 1B | 700 MB | ~0.5s | Good enough for suggestions |
| Phi-3 Mini 3.8B | 2.2 GB | ~1.5s | Better reasoning, heavier |
| Gemma 2 2B | 1.4 GB | ~0.8s | Good balance |

**Prompt structure:**
```
You are Nudge, a playful AI assistant. Based on the user's recent
activity, decide if there's something useful or fun to suggest.

Rules:
- Only suggest if you're confident it adds value
- Be playful and concise
- Output JSON with: { suggest: bool, type: string, title: string,
  body: string, data: object }
- If nothing useful, output: { suggest: false }

Recent activity:
{accumulated_context}

User preferences:
{feedback_history_summary}
```

**Example output:**
```json
{
  "suggest": true,
  "type": "price_comparison",
  "title": "Psst! About those Reese's Eggs... 👀",
  "body": "Walmart has them for $3.98 — $1.51 less than Amazon",
  "data": {
    "items": [
      { "store": "Walmart", "price": 3.98, "url_hint": "walmart.com" },
      { "store": "Amazon", "price": 5.49, "url_hint": "amazon.com" }
    ]
  },
  "web_lookup_needed": true,
  "lookup_queries": ["reeses eggs target price", "reeses eggs safeway price"]
}
```

### 6. Web Lookup (Enrichment)

**Purpose:** When the LLM identifies a nudge that would benefit from additional data (e.g., prices at stores the user hasn't visited), the container makes lightweight HTTP requests.

**Behavior:**
- Only triggered when the LLM outputs `web_lookup_needed: true`
- Simple GET requests to public URLs (store search pages, etc.)
- Parses response for specific data (prices, availability)
- Does NOT require API keys or accounts
- Falls back gracefully — if a lookup fails, the nudge just shows data from what was on screen

**Key constraint:** The web lookup runs inside the sandboxed container. It can reach the internet but cannot reach the Mac's local network, file system, or apps.

### 7. Nudge Coordinator (Mac App Side)

**Purpose:** Rate limiting, delivery, and feedback management.

**Rate limiting rules:**
- Max nudges per day: configurable (default 5)
- Minimum gap between nudges: 10 minutes
- Quiet hours: no nudges (default 10 PM – 8 AM)
- Duplicate suppression: don't nudge about the same topic twice

**Nudge types and their delivery:**

| Type | Notification | Insight Card |
|---|---|---|
| Price comparison | "Psst! Found a deal..." | Table with stores, prices, clickable links |
| Content extraction | "Quick grocery list?" | Checkable list with quantities |
| Fun observation | "You've been on X for 45 min" | Simple text card |
| Action items | "3 to-dos from your meeting" | Checkable items with assignees |
| Time awareness | "Just saying... 47 minutes" | Playful text, no card needed |

### 8. Feedback Loop

**Purpose:** Learn what nudges the user finds valuable over time.

**Signals captured:**
- Thumbs up / thumbs down (explicit)
- Save (strong positive signal)
- Dismiss (mild negative signal)
- Click-through on links (positive signal)
- Notification ignored (weak negative signal)

**How feedback is used:**
- Stored locally as a simple preference vector
- Fed back into the LLM prompt as: "User tends to like: price comparisons, cooking help. User dislikes: time awareness nudges."
- No ML training — just prompt engineering with preference history
- All feedback data stays local

### 9. Local Data Storage

**Technology:** SQLite (single file, easy to inspect/delete)

**What's stored:**
- Nudge history (title, type, timestamp, feedback)
- User preferences (max nudges, quiet hours, categories)
- Feedback signals
- Saved nudges and their content

**What's NOT stored:**
- Raw screenshots (never persisted to disk)
- VLM descriptions (kept in memory only, discarded after processing)
- Browsing history or app usage logs beyond the transparency view

**User controls:**
- View all stored data (transparency panel)
- Delete all data with one click
- Data auto-expires after 30 days

---

## Data Flow (End to End)

```
1. Screen Capture Engine takes screenshot
                    │
2. Screenshot sent via local socket to sandboxed container
                    │
3. VLM processes image → text description
                    │
4. Context Accumulator adds to rolling buffer
                    │
5. Every ~60 seconds, LLM evaluates context:
   "Is there something worth nudging about?"
                    │
            ┌───────┴────────┐
            │                │
      { suggest: false }   { suggest: true }
            │                │
         (do nothing)    6. Optional web lookup for enrichment
                             │
                         7. Nudge payload sent back to Mac app
                             │
                         8. Coordinator checks rate limits
                             │
                     ┌───────┴────────┐
                     │                │
                 (rate limited)   9. Deliver notification
                     │                │
                  (queue it)     10. User taps → Insight Card shown
                                      │
                                 11. User interacts:
                                     Save / Dismiss / 👍 / 👎
                                      │
                                 12. Feedback stored locally
                                      │
                                 13. Preferences updated for
                                     future LLM prompts
```

---

## Resource Management

### CPU / GPU
- VLM inference: uses Metal/MLX on Apple Silicon (~30% GPU for ~2s every 15s)
- LLM inference: ~10% CPU for ~0.5s every 60s
- Net impact: minimal, equivalent to a background video call
- Performance mode (on battery): increase capture interval to 30s, reduce LLM check to every 2 minutes

### Memory
- Container: ~2.5 GB RAM (models loaded in memory)
- Mac app: ~50 MB
- Total: ~2.5 GB — significant but manageable on 8 GB+ Macs

### Disk
- Container image + models: ~3 GB one-time download
- SQLite database: <10 MB typically
- No screenshot storage

### Battery
- Auto-pause on low battery (<20%)
- Performance mode reduces all intervals
- Estimated impact: ~10-15% additional drain during active use

---

## Security Model

### Threat model

| Threat | Mitigation |
|---|---|
| Screenshots contain sensitive data (passwords, banking) | Screenshots are never persisted to disk; processed in memory and discarded |
| Malicious model could exfiltrate data | Container is sandboxed — internet access but no local file access. Model weights are verified checksums |
| Local SQLite database stolen | Encrypt at rest with macOS Keychain-derived key |
| Someone reads nudge history | App requires Touch ID / password to open (optional) |
| Container escape | Apple Virtualization.framework provides hardware-level isolation |

### What the container CAN access
- Screenshots sent via local socket (images only)
- The internet (for web lookups)
- Its own local storage (model weights, temporary files)

### What the container CANNOT access
- Mac file system (documents, desktop, downloads)
- Mac applications (Mail, Messages, Notes)
- Mac keychain or passwords
- Mac network (localhost, other local services)
- Microphone, camera, or peripherals

---

## Installation & Onboarding Flow

```
1. User downloads Nudge.dmg from GitHub releases
2. Drag to Applications
3. First launch:
   a. App displays onboarding screen (2 permission toggles)
   b. User grants Screen Recording permission (macOS system dialog)
   c. User grants Notification permission (macOS system dialog)
   d. App downloads container image + models in background (~3 GB)
      - Progress bar shown, no user input needed
      - Takes 2-5 minutes depending on connection
   e. Container starts automatically
   f. "You're all set!" screen
4. App lives in menu bar from now on
5. First nudge appears within ~5 minutes of normal use
```

**Total time from download to first nudge: ~5-7 minutes**
**User decisions required: 0** (just permission dialogs)

---

## Technology Stack Summary

| Component | Technology |
|---|---|
| Mac app | Swift / SwiftUI |
| Screen capture | ScreenCaptureKit |
| Notifications | UserNotifications framework |
| Container runtime | Apple Virtualization.framework |
| Model runtime | MLX (Apple Silicon optimized) |
| Vision model | Moondream 2B |
| Language model | Llama 3.2 1B |
| Local storage | SQLite |
| Inter-process comm | Unix domain socket |
| Web lookups | URLSession (inside container) |

---

## Open Questions

1. **Minimum Mac specs?** Models need ~2.5 GB RAM. Should we require 16 GB Macs or offer a "lite mode" with smaller models for 8 GB?
2. **First nudge cold start:** How do we ensure the first nudge is good enough to hook the user? Consider a curated "first nudge" based on common activities.
3. **Model updates:** How do we ship updated/better models to users? Auto-update container images? Manual download?
4. **Offline web lookups:** When there's no internet, gracefully degrade to screen-only nudges (no price comparisons across unvisited stores).
5. **Multiple monitors:** ScreenCaptureKit supports multi-monitor — do we capture all screens or just the focused one?

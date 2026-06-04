---
title: "Developer Tools"
owners: ["serenakeyitan"]
---

# Developer Tools Domain

Tools and extensions that improve GitHub transparency and developer experience, with a focus on exposing hidden metrics and quality signals.

## Projects

### real-stars
Chrome extension that analyzes GitHub repositories to detect and expose fake stars using multiple detection algorithms.

**Key Design Decisions:**
- Privacy-first: All analysis runs locally in browser
- Dual detection: MAD burst detection + per-user account scoring
- Audience-aware: Suppresses false positives on legitimate non-developer lists
- Two products, one algorithm: Extension and dashboard share exact same detection logic
- 1000-star confidence gate to avoid false accusations

**Technical Architecture:**
- Chrome Extension Manifest V3
- Service worker for background processing
- Cloudflare Worker for OAuth only (no data collection)
- 7-day caching with schema versioning
- Direct GitHub API calls from browser

## Principles
- User privacy is paramount - no telemetry, no backend data collection
- Transparency in algorithms - all detection logic is open source
- Conservative detection - prefer under-detection over false positives
- Single source of truth for algorithms - no duplicated logic
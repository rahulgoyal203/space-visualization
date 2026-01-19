# Discovery: Space Visualization Platform

**Status**: Direction Chosen
**Date**: January 19, 2026
**Chosen Direction**: Web App First (Three.js + satellite.js)

---

## Executive Summary

After comprehensive research across 8 parallel investigations (market analysis, open source landscape, user pain points, technology options, adjacent solutions, failure autopsy, monetization analysis, and Flightradar24 deep dive), the opportunity for a "Google Earth for Space" is validated and timely.

The space visualization market is bifurcated between sophisticated enterprise tools (Ansys STK at $100K+/year, LeoLabs, Slingshot) and fragmented, ugly consumer apps. With 9M+ Starlink subscribers, 45,000 satellites launching by 2032, and growing public concern about space debris, the window for a beautiful, accessible "Flightradar24 for space" is open now.

The recommended path is a **web-first approach** using Three.js + satellite.js, prioritizing speed to market and viral potential via shareable URLs. This mirrors Flightradar24's successful trajectory from hobby project to $500M valuation.

---

## Problem Statement

### The Problem
**Space enthusiasts, educators, and the growing public interested in space lack an accessible, beautiful, real-time visualization of satellites and space debris.** Existing tools are either ugly enterprise software or basic consumer trackers with frustrating inaccuracies.

### Target Users
| Persona | Size | Pain Level | Willingness to Pay |
|---------|------|------------|-------------------|
| Space enthusiasts/hobbyists | ~500K globally | High | $5-15/month |
| Astrophotographers | ~100K | Very High | $10-20/month |
| Educators/teachers | ~200K | Medium | $2-10/student/year |
| Starlink subscribers | 9M+ | Medium | Free (gateway) |
| Media organizations | ~10K | High (when needed) | $5K-50K/event |
| Satellite operators (B2B) | ~500 | Very High | $10K-500K/year |

### Current Solutions & Why They Fail

| Solution | What It Does | Why It Fails |
|----------|--------------|--------------|
| Heavens-Above | Pass predictions, web tracker | Dated UI (2005 aesthetic), confusing navigation |
| N2YO | 2D web tracker | No 3D, basic features |
| ISS Detector | Mobile app for passes | Notifications break after updates, limited satellites |
| Star Walk/Satellite Tracker | Mobile AR | Paywall locks most satellites, subscription fatigue |
| Stellarium | Desktop planetarium | Satellites are secondary, no real-time |
| KeepTrack.space | Open source 3D tracker | Great but targets professionals, not consumers |
| Ansys STK | Enterprise mission planning | $100K+/year, overkill for consumers |
| Privateer | "Waze for space" | Early stage, limited features |

---

## Research Findings

### Market Landscape

**Market Size (Growing Rapidly)**:
- Space Situational Awareness: $2.2B (2025) → $4.2B (2032), 9% CAGR
- Astronomy Apps: $450M-$3B depending on definition, 7-20% CAGR
- AR Stargazing Apps: $1.1B (2024) → $5.2B (2033), 17% CAGR

**Key Players**:
| Tier | Players | Status |
|------|---------|--------|
| Enterprise SSA | LeoLabs, Slingshot, COMSPOC | Well-funded, B2B focused |
| Consumer | Star Walk, ISS Detector, Heavens-Above | Fragmented, dated |
| Emerging | Privateer ($56M), KeepTrack (open source) | Opportunity window |

**Gap Analysis**: No one has built "Flightradar24 for space" - a beautiful, accessible, real-time visualization that delights consumers while being accurate enough for enthusiasts.

### Open Source Landscape

**Core Libraries (Use These, Don't Reinvent)**:
| Library | Purpose | Status |
|---------|---------|--------|
| satellite.js | SGP4/SDP4 orbital propagation | Industry standard, battle-tested |
| globe.gl / three-globe | WebGL globe visualization | 2.7K stars, very active |
| tle.js | TLE parsing utilities | Active, helpful |
| ootk-core | Modern TypeScript alternative | Growing |

**Reference Project**: KeepTrack.space (1.1K stars) - most complete open source tracker, used by 18th Space Defense Squadron. Demonstrates 64K objects at 60fps is achievable.

### User Pain Points (Direct Quotes)

1. *"Did not accurately show me a single visible pass"* - Prediction accuracy is broken
2. *"Shows visible passes during daylight hours"* - Doesn't consider sun position
3. *"Recently, notifications stopped working"* - Apps break after updates
4. *"Phone latency of +1.260 seconds - when transit duration is 0.64 seconds, you might as well stay home"* - Timing precision matters for photographers
5. *"Not intuitive at all, no idea where to start"* - UX is terrible across the board

**Key Insight**: Users don't just want data - they want to experience awe-inspiring moments without disappointment. A missed ISS pass after waking up at 4am has a disproportionately high emotional cost.

### Technology Findings

**Rendering 40,000 Objects at 60fps**: Achievable with instanced rendering
- Three.js `InstancedMesh`: Single draw call for all objects
- WebGL 2.0 with custom shaders
- Web Workers for SGP4 propagation off main thread

**Recommended Stack**:
```
Rendering:    Three.js + globe.gl
Propagation:  satellite.js (or ootk-core)
Framework:    React + TypeScript
Build:        Vite
Data:         CelesTrak API (free TLEs)
```

### Adjacent Solutions Learnings

**Flightradar24 ($500M valuation)**: The blueprint
- Free tier genuinely useful (don't paywall the wow)
- Viral growth from news events (crashes, celebrity flights)
- Crowdsourced data network (50K receivers)
- Premium for history, no ads, extra features
- B2B API for airlines, airports, media

**Apply to Space**:
- Free: Real-time tracking, basic info
- Viral hooks: ISS passes, Starlink trains, reentry events
- Premium: Historical data, detailed predictions, no ads
- B2B: Satellite operators, insurers, media licensing

### Failure Lessons

**Don't Do This**:
1. ❌ Treat monetization as afterthought (47% of startups fail from this)
2. ❌ Over-rely on single data source (Space-Track outages happen)
3. ❌ Build platform-specific first (Heavens-Above lost iOS)
4. ❌ Create hardware dependency (TrackR died, hardware became worthless)
5. ❌ Expect donations to sustain business (SpaceEngine had to go paid)

**Do This**:
1. ✅ Plan monetization from day one (freemium model)
2. ✅ Multiple TLE sources with fallbacks
3. ✅ Web-first, then mobile
4. ✅ Software-only, no hardware lock-in
5. ✅ Clear premium value proposition

### Monetization Path

**Stage 1 (Months 0-12): Consumer Foundation**
- Free app with ads for non-paying users
- Premium tier $4.99/month (detailed predictions, no ads, custom alerts)
- Target: 100K users, 3% conversion = $180K ARR

**Stage 2 (Months 12-24): Expansion**
- Developer API with usage-based pricing
- Educational licensing ($500-2K/school)
- Media licensing for news organizations
- Target: $500K-1M ARR

**Stage 3 (Months 24-36): Enterprise**
- Enterprise space situational awareness features
- Satellite operator tools
- Government pilot programs
- Target: $2M-5M ARR

---

## Decision

### Options Considered

| Option | Score | Why/Why Not |
|--------|-------|-------------|
| **Web App First** | 4.17 ⭐ | Fastest to market, highest viral potential, proven stack |
| Native Mobile | 3.72 | Best AR, but 3x slower, two codebases |
| Hybrid PWA | 3.79 | Good compromise, but iOS PWA support limited |
| Web + API | 3.86 | Multiple revenue streams, but slower MVP |

### Chosen Direction

**Web App First** with Three.js + satellite.js + React

**Rationale**:
1. **Speed to market is critical** - Privateer has $56M. Window is open but narrowing.
2. **Viral potential** - Shareable URLs beat app install friction for growth.
3. **Validation before investment** - Prove demand before building native mobile.
4. **Technical simplicity** - One codebase, iterate fast.

---

## Proposed Solution

### Vision
A beautiful, real-time 3D visualization of everything orbiting Earth - the "Google Earth for space" that makes orbital mechanics intuitive and satellites visible to everyone.

### MVP Scope (4-8 weeks)
1. **3D Earth with all tracked satellites** (~30,000 objects)
2. **Search and filter** by name, type, country, constellation
3. **Click to see details** (owner, mission, launch date, orbit type)
4. **ISS/Starlink pass predictions** for user's location
5. **Time scrubbing** (forward/backward through orbits)
6. **Shareable URLs** for specific views/satellites
7. **Basic premium tier** (no ads, more detail)

### Tech Stack

```
┌─────────────────────────────────────────────────┐
│                   Frontend                       │
├─────────────────────────────────────────────────┤
│  React + TypeScript + Vite                      │
│  Three.js + globe.gl for 3D visualization       │
│  satellite.js for orbital calculations          │
│  TailwindCSS for styling                        │
└─────────────────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────┐
│                   Data Layer                     │
├─────────────────────────────────────────────────┤
│  CelesTrak API for TLE data                     │
│  IndexedDB for client-side caching              │
│  Web Workers for SGP4 propagation               │
└─────────────────────────────────────────────────┘
```

### Differentiation
1. **Beautiful design** - Current tools look like 2005. Make it stunning.
2. **Instant access** - No download, just a URL. Works everywhere.
3. **Shareable moments** - "Look at this view" spreads organically.
4. **Accurate enough to trust** - No more missed passes.
5. **Educational context** - "This is Voyager 1, launched 1977, now 15 billion miles away."

---

## Validation Plan

Before full build:
- [ ] **Technical spike**: Render 40K satellites at 60fps on mobile Chrome
- [ ] **Landing page**: "Coming soon" with email capture, measure signups
- [ ] **User interviews**: Talk to 5 space enthusiasts about current tools
- [ ] **Competitive watch**: Monitor Privateer's public progress

---

## Next Steps

1. [ ] **Create GitHub repository** - Initialize project structure
2. [ ] **Run technical spike** - Verify 40K object performance
3. [ ] **Set up landing page** - Capture early interest
4. [ ] **Run `/strategy`** - Plan detailed architecture
5. [ ] **Run `/implement`** - Build the MVP

---

## Appendix: Key Research Sources

### Market & Competition
- Flightradar24 business model: $500M valuation, $41M revenue, 52% margins
- Space Situational Awareness market: Fortune Business Insights
- Privateer funding: $56M Series A (May 2024)
- LeoLabs: $129M+ total funding
- Slingshot Aerospace: $173M total funding

### Technology
- satellite.js: 1.5M+ npm downloads, industry standard
- globe.gl: 2.7K GitHub stars, actively maintained
- KeepTrack.space: Reference architecture for 64K objects at 60fps
- WebGPU: 150x faster than CPU for particle rendering

### User Research
- App Store reviews for Star Walk, ISS Detector, Heavens-Above
- Reddit r/astrophotography, r/Starlink, r/space discussions
- Cloudy Nights forum threads on satellite tracking frustrations
- Hacker News discussions on space visualization

### Business Model Research
- Flightradar24: Freemium + subscriptions + B2B API
- Star Walk: Freemium with aggressive subscription push
- ISS Detector: Free + paid extension packs
- KeepTrack: Open source (AGPL), no monetization

---

*Discovery conducted January 19, 2026. No code written. Ready for implementation planning.*

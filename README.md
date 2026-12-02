# Weva | DocuMap

**Current Version:** `v0.1.0-alpha (POC)`

DocuMap is an architectural code-mapping engine designed to reduce cognitive load during developer onboarding. It separates codebase analysis (AI-assisted) from visual navigation (deterministic, zero-token rendering) using a single hierarchical JSON source of truth.

Part of the **Weva** ecosystem (*We are the value*).

## Architecture & Philosophy

DocuMap operates on strict separation of concerns:

1. **Analyzer (`/analyzer`):** Scans a codebase and outputs a single, sanitized `documap.json` covering 3 abstraction layers (Macro neighborhoods, Architecture modules, Micro logic) with a locked layout direction (`LR` or `TD`).
2. **Navigator (`/navigator`):** A pure, deterministic Node.js engine that slices `documap.json` by layer and expanded neighborhoods, generating spatially locked Mermaid diagrams using Dummy Nodes, arrow remapping, and invisible anchors (`~~~`) at zero AI cost.
3. **Pilots (`/pilots`):** Real-world reference maps used as golden data for testing and validation.

### Dual-Tier Direction (Community vs. Enterprise)
* **Community (Current Focus):** Open Plain-JSON standard (`community_plain_json`) for transparent open-source onboarding.
* **Enterprise (Phase 2 - Planned):** Encrypted binary format (AES-256), in-memory on-premise viewer, forensic watermarking, and automated CI/CD syncing.

## Development Roadmap & Progress

### Stage 1: Community Core & Pilots
- [x] **Schema Specification (`v1.0.0`):** 3-layer hierarchy, fixed neighborhood anchors (`order`, `entryNodeId`, `exitNodeId`, `dummyNode`), and `accessLevel` fields.
- [x] **Analyzer Prompt (`v3`):** Full codebase scan with zero-leak security rules and dynamic `layout.direction`.
- [x] **Deterministic Navigator (`navigator.js`):** CLI Mermaid generator with spatial locking, arrow remapping, and orphan-node anchoring.
- [x] **Pilot 1 (`dog-gallery-app`):** Layer 1 full MERN map generated and verified.
- [ ] **Schema Validator:** Deterministic Node.js script validating ID uniqueness, edge integrity, and zero secret leaks.
- [ ] **Delta Analyzer (`patch.js`):** `git diff`-based incremental updates to cut token usage by ~90%.
- [ ] **Interactive Semantic Zoom (`viewer.html`):** Browser-based Pan/Zoom viewer triggering Navigator layers on zoom thresholds.
- [ ] **Hard Gate Pilot (`weva-core`):** Full automated architectural map of the Weva core backend.

### Stage 2: Enterprise Security (Deferred)
- [ ] Encrypted binary format & RAM-only desktop viewer.
- [ ] Forensic watermarking & CI/CD Shadow Maps for PR architecture checks.

## Quick Start

Run the deterministic navigator against the existing pilot map:

```bash
# Layer 1: Macro overview (all neighborhoods collapsed)
node navigator/navigator.js --input=pilots/dog-gallery-app/layer1.json --layer=1

# Layer 2: Expand Client neighborhoods
node navigator/navigator.js --input=pilots/dog-gallery-app/layer1.json --layer=2 --expand=ClientUI,ClientServices

# Layer 3: Deep dive into Backend & Data Layer (saved to Markdown)
node navigator/navigator.js --input=pilots/dog-gallery-app/layer1.json --layer=3 --expand=BackendServer,DataLayer --output=pilots/dog-gallery-app/backend-l3.md
```

##

### _bulit with ❤️ by weva communuty_
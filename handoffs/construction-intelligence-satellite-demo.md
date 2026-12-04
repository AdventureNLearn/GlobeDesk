# Construction Intelligence Satellite (CIS) — Full Handoff Package

**Live Demo Goal for Tonight:** Interactive PC-first mock-up of an Earth-orbiting Construction Intelligence Satellite that explodes into labeled major components. Each component is selectable with descriptions, function, and nested internals. Integrates Structa-style AI dashboard, plans, cross-sections, notes, drawings, digital twin, zone status, and regulatory/permit data.

## Two Full Realistic UI Functionality Images

**Image 1 — Exploded Satellite Command View**  
Main interactive state: satellite exploded, major systems labeled and selectable, drawing + twin panels open.

**Image 2 — Component Detail + Drawing Integration**  
Selected component exploded further, with internal parts, function description, and linked drawings.

## Comprehensive Build Kit

### Core Interaction Model
- **Default state:** Assembled satellite in orbit around Earth.
- **Explode toggle:** Separates into 8–12 major systems with leader lines and labels.
- **Selection:** Click component → highlight, detail panel opens.
- **Nested explode:** Further explode selected component into internals.
- **Linked views:** Open related drawings, digital twin, or regulatory data.

### Major Component Breakdown

| Component | Description | Function | Nested Modules | Linked Views |
|-----------|-------------|----------|----------------|--------------|
| Command Module | Central control & user interface | Hosts dashboard, selection, and navigation | UI Core, Operator Station | Full dashboard |
| Digital Twin Projector | Holographic 3D model engine | Renders live site digital twins | Model Engine, Overlay System | 3D Twin + Zone Map |
| Drawing Vault | Technical document repository | Stores & displays plans, sections, notes | Sheet Manager, Annotation Layer | Floor Plans, Cross-Sections |
| Data Array | Regulatory & permit intelligence core | Syncs AHJ data, compliance, alerts | Graph Engine, Alert Processor | AI Alerts, Permit Status |
| Power Core | Energy and systems management | Powers station and tracks site resources | Power Distribution, Monitoring | Site Indicators, Budget |
| Sensor Array | Real-time site observation | Feeds live progress and conditions | Imaging, Telemetry | Live Feed, Weather |
| Solar Arrays | Primary power generation | Sustains orbital platform | Array Panels, Tracking | Status only |
| Structural Frame | Main chassis and docking | Holds all modules together | Frame Segments, Docking Ports | Exploded view base |

### UI Layout (PC First)
- **Center stage:** 3D satellite (assembled or exploded) + Earth backdrop.
- **Left rail:** Project list / zone map / progress gauges.
- **Right rail:** Detail panel for selected component + AI alerts.
- **Bottom or floating:** Drawing Viewer (plans, cross-sections, notes).
- **Top bar:** Project switcher, explode toggle, search, live status.

### Data Schema (Minimal for Demo)
```json
{
  "satellite": {
    "components": [
      {
        "id": "drawing-vault",
        "name": "Drawing Vault",
        "description": "Secure repository for all project drawings and annotations.",
        "function": "Stores, versions, and displays floor plans, cross-sections, and notes.",
        "internals": ["Sheet Manager", "Annotation Layer", "Version Control"],
        "linkedViews": ["floor-plan", "cross-section"]
      }
    ]
  },
  "project": {
    "name": "Northpoint Tower",
    "progress": 68,
    "zones": [],
    "drawings": []
  }
}
```

### Immediate Build Priorities for Bot
1. Assembled satellite in orbit scene.
2. Explode animation + labeled major components.
3. Click → detail panel with description + function.
4. Drawing viewer panel (static plans + sections for demo).
5. Digital twin panel linked to a sample project.
6. Wire so selecting a component highlights related drawings or twin elements.

### Handoff Prompt for Bot
```
Build a live PC demo of the Construction Intelligence Satellite on the site.

Core requirements:
- Interactive 3D satellite in Earth orbit that can explode into labeled major components.
- Click any component to open a detail view with description, function, and nested internals.
- Include a drawing viewer that shows floor plans, cross-sections, and notes.
- Include a digital twin view of a sample construction project with zone status and progress.
- Use the component list and data schema provided.
- PC-first, dark modern holographic UI.
- Make it functional and impressive for a same-day demo.

Start with the exploded satellite + selectable components + detail panel, then layer in drawings and twin.
```

---
This package is complete and ready for direct handoff to bot. Nothing omitted.

# Product Notes | 产品笔记 | Produktnotizen

> Ongoing notes connecting MTT knowledge to telerehab product design decisions.  
> 连接 MTT 知识与远程康复产品设计决策的持续笔记。  
> Laufende Notizen zur Verbindung von MTT-Wissen mit Telereha-Produktentscheidungen.

---

## Design Principles | 设计原则 | Designprinzipien

1. **Clinical boundary first** — the app supports, not replaces, therapist judgment
2. **Data must be actionable** — only collect what the therapist can actually act on
3. **Patient friction must be minimal** — input takes < 60 seconds per session
4. **Safety over engagement** — alert logic prioritizes harm reduction, not streaks

---

## Core User Types | 核心用户类型 | Nutzertypen

| User | Primary need | Key screen |
|------|-------------|------------|
| Patient | Know what to do today, report how it went | Daily session view |
| Physiotherapist | See who needs attention, approve progression | Dashboard / alert feed |
| (Future) Caregiver | Confirm patient completed session | Summary notification |

---

## Feature Ideas Log | 功能想法记录 | Feature-Ideen

> Add entries as they come up during exercise library and scenario work.

| Date | Idea | Source | Priority | Status |
|------|------|--------|----------|--------|
| | | | | |

---

## Open Design Questions | 待解决设计问题 | Offene Fragen

- Who controls progression decisions — therapist only, algorithm suggestion, or hybrid?
- What is the minimum therapist review frequency to maintain safety in post-discharge context?
- How to handle non-compliance without creating shame or anxiety in patient?
- Multi-angle capture: feasible for home use, or requires clinic setup?
- How to present asymmetry data to non-technical patients in a meaningful way?

---

## Competitive Reference | 竞品参考 | Wettbewerbsreferenz

| Product | Strength | Gap relevant to this project |
|---------|----------|------------------------------|
| Caspar Health | Structured exercise delivery, PT integration | Limited movement quality feedback |
| Kaia Health | App-based PT for MSK | Algorithm-driven, less PT involvement |
| Lindera | Fall risk assessment via video | Not exercise delivery |
| Hinge Health | Strong US MSK rehab app | Not Germany-focused, no MediaPipe angle data |

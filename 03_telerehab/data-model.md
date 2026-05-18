# Telerehab Data Model | 远程康复数据模型 | Telerehab-Datenmodell

> Design notes for exercise tracking, patient input, and therapist dashboard logic.  
> 运动跟踪、患者输入与治疗师看板的数据设计笔记。

---

## Core Entities | 核心实体

### Exercise Record (per session)
```
exercise_id       string    — links to exercise library
session_date      date
sets_completed    int
reps_per_set      int[]
duration_sec      int       — optional, for timed exercises
pain_before       int       — NRS 0–10
pain_during       int       — NRS 0–10
pain_after        int       — NRS 0–10
rpe               int       — Borg 6–20
arm_use           bool      — for STS; extend per exercise
notes             string    — patient free text
video_captured    bool
asymmetry_flag    bool      — auto or patient-reported
```

### Session Summary
```
session_id        string
patient_id        string
date              date
program_id        string
completion_rate   float     — % of planned exercises done
overall_rpe       int
overall_pain_peak int
therapist_flag    bool      — triggered by alert rules
```

### Alert Rules | 预警逻辑
```
IF pain_after > pain_before + 2  → flag for therapist review
IF pain_during > 5 (NRS)         → flag + suggest regression
IF completion_rate < 50%          → adherence alert
IF asymmetry_flag = true (3 consecutive sessions) → review prompt
```

---

## MediaPipe Joint Mapping | 关节追踪映射

| Exercise | Key Joints | Camera Position | Metrics |
|----------|-----------|-----------------|---------|
| Sit-to-Stand | Hip, Knee, Ankle | Sagittal | Knee flexion angle, hip extension angle |
| Step-Up | Hip, Knee | Sagittal | Knee valgus (frontal view needed) |
| Shoulder External Rotation | Shoulder, Elbow | Frontal | Rotation angle |
| Single-Leg Stance | Hip, Knee, Ankle | Frontal | Lateral trunk shift, knee alignment |
| Bird-Dog | Spine, Hip | Sagittal | Lumbar curve, arm/leg extension |

> Note: Multi-angle capture improves validity. Single-angle has known blind spots.

---

## Therapist Dashboard Fields | 治疗师看板字段

| Field | Type | Update frequency |
|-------|------|-----------------|
| Pain trend (7-day) | line chart | per session |
| Completion rate | % bar | weekly |
| RPE trend | line chart | per session |
| Flagged sessions | count + list | real-time |
| Exercise progression status | per exercise | weekly |
| Last session date | date | per session |
| Patient notes | text log | per session |

---

## Open Questions | 待解决问题

- How to handle exercises where reps vs. time are both valid? (unified field or separate?)
- What is the minimum viable therapist review frequency to maintain safety? (weekly? bi-weekly?)
- How to represent regression/progression decisions in the app — therapist-controlled or algorithm-suggested?
- NRS during exercise: is self-report mid-exercise realistic, or better as post-set?

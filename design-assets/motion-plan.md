# Motion plan — Emil and ask-emil

Calm precision, a first-visit introduction, readable functional data. UI/UX presets are candidates only; CSS/IntersectionObserver is sufficient, no GSAP dependency.

| Element | Role / purpose / frequency | Trigger | Recipe | Reduced motion |
|---|---|---|---|---|
| Brand headline | Lead/hierarchy and delight/rare | Load |12px rise+opacity600ms cubic-bezier(.23,1,.32,1) |160ms fade/no movement |
| Intro | Support/context/rare | Load60ms later |8px rise+opacity500ms same curve |No delay/transform |
| Hero photograph | Support/first-visit context/rare | Load100ms later |scale1.025→1/opacity700ms |160ms fade |
| Section heading groups | Discovery/occasional | Enter viewport once |12px rise/opacity500ms,unobserve |160ms fade/no transform |
| Contact buttons | Feedback/occasional | Pointer press |scale.97/100ms press,160ms release |No transform; keyboard immediate |
| Photo/link arrows | Feedback/occasional | Fine-pointer hover |scale1.02/240ms,arrow4px/180ms |Static |

Overlap: headline0–600, intro60–560, photo100–800. CTA/address/rating/hours static immediately. Reject moving contact facts,rating counters,barber-pole loops,parallax,scroll lock and carousels. Native FAQ/anchors instant. No-JS content visible; focus reveals hidden heading groups. Interactions use retargetable transitions,one-shot load sequences use keyframes.

# Motion review

| Before | After | Why |
| --- | --- | --- |
| Candidate entrance for all descendants | Title/support/photo only;CTA static | Immediate action,one entrance per container |
| Potential repeated scroll motion | Observer unobserves | Once-only discovery |
| Potential moving keyboard feedback | focus-visible excluded;native FAQ instant | No keyboard wait |
| Normal movement under reduced setting | 160ms fade,transform none | Gentle feedback without spatial movement |

Approve against review-animations/STANDARDS.md. Strong(.23,1,.32,1); transform/opacity only. UI100–240ms,first-visit marketing500–700ms explicitly justified. CSS transitions retarget; load keyframes have no repeating/exit state. No ease-in,scale0,transition-all or loops. Hover gated fine pointer.

Browser390/768/1440 no overflow;responsive photos loaded;3heading groups reveal and remain visible;FAQ keyboard Enter opens;reduced headline computed fade/transform none. Focus contrast on cream/charcoal. No physical-device or frame-profiler claim.

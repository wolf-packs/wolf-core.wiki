# Wolf Schedule and Roadmap
Below is the schedule and roadmap for Wolf. Please note that these dates and feature plans are all subject to change.

## Schedule
| Release	| Time frame*        |
| :-----------: |:------------------:|
| 2.0.0         | Q4 2018            |
| 1.2.x         | Q4 2018            |
| 1.1.x         | Q4 2018            |
| 1.0.0         | Q3 2018 - Complete |

_* References to yearly quarters (Q1, Q2, Q3, Q4) are calendar-based_

## 2.0.0 Features
- Slot tags (to facilitate NLP entity.name matching).. decouples `slotName` and `entity.name`
- slotData API endpoint
- Flexible ability get function. (supports asynchronous operations)
- No Redux Dev Tool dependency

## 1.2.0 Features
- Ability dependencies

## 1.1.0 Features
- Integration patterns defined (`ability.ts` hot swap/loading)
- Cancellation (conversation and ability level) [Issue #46](https://github.com/great-lakes/botbuilder-wolf/issues/46)
- More Robust `nextAbility` support [Issue #60](https://github.com/great-lakes/botbuilder-wolf/issues/60)

## 1.0.0 Features
- Defined `ability.ts` interface
- Basic `nextAbility` support (ability branching)
- Automatic slot detection/filling
- Automatic detection of completed abilities
- Asynchronous support for ability `onComplete`
- Slot level validation
- Slot level required confirmation (slot dependencies)
- Types fully defined for TypeScript use
- Redux Remote DevTools support
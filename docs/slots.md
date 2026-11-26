# Slots – Working Document

## Overview: open Slots
- [Accordion (Beta)](#accordion-beta) (4 open)
- [Badge](#badge) (1 open)
- [Card (Beta)](#card-beta) (1 open)
- [CustomSelect (Beta)](#customselect-beta) (3 open)
- [Input](#input) (1 open)
- [Notification](#notification) (3 open)
- [Popover (Beta)](#popover-beta) (2 open)
- [Select](#select) (1 open)
- [Tag (Beta)](#tag-beta) (1 open)
- [Textarea](#textarea) (1 open)

## Concept
The slot concept (naming, properties, layout specs, Floating Container) is documented in the Design Power: `powers/db-ux-ds-design/steering/design-library.md`, sections 2.5 (FloatingContainer) and 3.5 (Slots).

This document tracks the working status per component.

## Core
### Accordion (Beta)
- [x] _Children_ below text
- [ ] _Headline_ right to Headline text
- [ ] _Start Slot/Children/End Slot_ for headline
- [ ] _Start Slot/Children/End Slot_ for content
#### Design
- [x] Slot helper component → ❌ deprecated
- [ ] _Children_: preferred components = Badge Text
- [x] Accordion List as _Children_ in main component 🔥 READY FOR RELEASE
- [x] removing Slot helper component 🔥 READY FOR RELEASE
---
### Badge
- [x] Text: _Children_ right to text
- [ ] Text: _Start Slot_ left to text, e.g. for icons ([core#596](https://github.com/db-ux-design-system/core/issues/596))
#### Note
- Dot and Icon have no _Children_ in Design
---
### Button ✅
- [x] _Children_ right to text
---
### Card (Beta)
#### Design
- [x] Main component with Slot helper → ❌ deprecated
- [x] removing deprectated main component 🔥 READY FOR RELEASE
#### Development
- [ ] _Start Slot, End Slot_
---
### Checkbox ✅
- [x] _Children_ right to label
---
### CustomSelect (Beta)
- [ ] _Start Slot, Children, End Slot_
- [ ] List Item: _Children_ right to label (horizontal)
- [ ] List Item: _End Slot_ (horizontal), suggestion: Badge
#### Design
- [x] Dropdown: List in _Children_ (vertical) READY FOR RELEASE
- [x] Tag list in _🎨 Tag List_ (horizontal) READY FOR RELEASE
---
### Drawer ✅
- [x] _Children_
##### Design
- [x] Slot helper component → ❌ deprecated READY FOR RELEASE
- [x] removing Slot helper component 🔥 READY FOR RELEASE
#### Drawer Header
- [x] _Start Slot, End Slot_ READY FOR RELEASE
---
### Infotext ✅
- [x] _Children_ right to text
---
### Input
- [ ] _Start Slot, Children, End Slot_
---
### Link ✅
- [x] _Children_ right to text
---
### Notification
- [x] _Children_ below text
- [ ] Image in _Start Slot_ 🔥
- [ ] Timestamp in _Timestamp_ 🔥
---
### Popover (Beta)
- [ ] _Start Slot, Children, End Slot_
#### Design
- [x] _Start Slot, Children, End Slot_
- [x] Main component with Slot helper → ❌ deprecated
- [x] removing deprectated main component 🔥 READY FOR RELEASE
#### Development
- [ ] _Start Slot, End Slot_
---
### Radio ✅
- [x] _Children_ right to label
---
### Section (Beta) ✅
- [x] Main component with Slot helper → ❌ deprecated
- [x] removing deprectated main component 🔥 READY FOR RELEASE
---
### Select
- [ ] _Start Slot, Children, End Slot_
---
### Switch ✅
- [x] _Children_ right to label
---
### Tag (Beta)
- [x] _Children_ right to text
- [x] _Content_ right to icon
- [ ] renaming _Content_ to _Start Slot_ (tbd)
##### Design
- [x] Slot helper → ❌ deprecated
- [x] removing Slot helper 🔥 READY FOR RELEASE
---
### Textarea
- [ ] _Start Slot, Children, End Slot_
---
### Tooltip (Beta) ✅
- [x] _Children_ right to text

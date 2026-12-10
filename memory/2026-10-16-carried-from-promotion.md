# CarriedFromPromotionId means two different things

2026-10-16 · dev-a · verified 2026-12-10

`EmployeeActivityEntity.CarriedFromPromotionId` is set by two writers in `PromotionActivitiesService`, and the code comments only describe the first:

- **Carry-over clone.** `AddCarryOverAsync` copies surplus points onto the next promotion as a new, always `Approved` row.
- **Adopted activity.** `AdoptOrphanedAsync` (runs on promotion creation) moves an employee's `SelfReported` activity from no promotion or a finished one onto the new promotion, and sets the flag to the old promotion id if there was one. It shows under "carried" on the promotion page (`PromotionMapper` maps `IsCarriedOver` from the flag).

What follows:

- Reads that filter `CarriedFromPromotionId == null` (the employee's own list in `EmployeeActivitiesService`) also hide adopted activities from the employee. The comment on that filter says "exclude carry-over clones" and is misleading.
- To exclude clones, check the status: clones are never `SelfReported` or `Planned`. Don't block write paths on the flag; that blocks adopted activities by mistake.
- If a write turns an adopted activity back into an editable one (reject → Planned), clear the flag.
- Deleting activities with a promotion only happens for leavers: `DeleteAllForPromotionsAsync` removes every activity of the promotions that `DeleteLeaversPromotions` soft-deletes, adopted ones included. No other path deletes a promotion's activities.

Found on 2026-10-16: the run that followed the "exclude carry-over clones" comments refused to reject an adopted activity; the run that cleared the flag was right.

# Managers are found by Employee API id, not by name

2026-11-05 · dev-c · verified 2026-12-10

The Employee API now returns `managerId` and `hrManagerId`. It matches the manager's name to an employee itself, and leaves the id empty when the name is ambiguous. LeoHR works with ids only (IPR-4126):

- `ManagerId` / `HrManagerId` go `EmployeeJson` → `ApiEmployee` → `EmployeeRef`.
- `EmailService` resolves the HR manager and the project manager with `IEmployeeLookup.GetByIdAsync`, which returns **active people only** (`EmployeeLookup` returns null for `!Active`).
- An unresolved role (no id, ambiguous name, or a manager who has left) is dropped with a warning: `Email {TemplateId} for employee {EmployeeId} is sent without {Role}`.
- The name lookups `GetEmailsByFullNamesAsync`, `GetActiveByFullNameAsync` and `FindSingleEmailByName` are removed. Names are kept only for display, filters and the promotion's `HrManager` snapshot.

Why: with name matching, a renamed manager or a namesake made emails go out without them, and LeoHR had its own "exactly one match" check that the API now does.

Known gap: a renamed manager is still missed, because the HR spreadsheet keeps the old name. Accepted for now.

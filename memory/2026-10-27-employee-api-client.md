# Employee API client caches the employee list

2026-10-27 · dev-b · verified 2026-12-10

`EmployeeApiClient.GetAllAsync` returns the whole employee list and caches it in `IMemoryCache`:

- key `employee-api:all`, lifetime `EmployeeApi:CacheExpirationMinutes` (default 60);
- a second copy under `employee-api:all:stale`, kept 12 hours. If a fetch fails and the stale copy exists, it is served with a warning in the log. With no copy at all, `GetAllAsync` throws to the caller;
- a static semaphore stops concurrent refreshes; `GetByIdAsync` reads from the same list, but catches a failure and returns `null` with a warning, so an outage with no cached copy looks like an unknown employee.

So an Employee API outage shorter than 12 hours doesn't reach users; a longer one shows up as errors. And calling `GetAllAsync` several times in one request is cheap: don't pass an already fetched list through services just to save a call. `OnboardingFlowData` catches a directory failure and shows flows without warnings.

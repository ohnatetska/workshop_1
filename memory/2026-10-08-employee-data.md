# Employee data is personal data

2026-10-08 · dev-a · verified 2026-12-10

LeoHR holds employee records, promotions, activities and onboarding data. Under GDPR that is personal data.

**Rule for new code:** log and return employee ids, not names or emails. Treat logging, exports and new endpoints as sensitive, and flag any change that widens who can see the data.

**Access today:** the `LeoHRManage` claim (read / write / read+write) gates employees, promotions and activities (`Policies.ManageRead`, `Manage`, `ManageAdmin`); the `LeoHROnboarding` claim gates onboarding (`OnboardingWrite`, `OnboardingAdmin`). Onboarding task assignees without the claim see only their own tasks (`OnboardingTasks`). Integrations use the `leohr.integrations` scope. There are no export endpoints.

**Where the code already breaks the rule** (don't copy these, fix them when you touch the file):

- `SmtpHttpClient` logs recipient addresses: the whitelist drop line (`{Dropped}`) and the send failure `Failed to send email to {Recipients} (+{CcCount} in CC)`.
- `PromotionsService` puts the employee's full name in the duplicate-promotion error returned to the client.

Everything else logs ids (`EmployeeId`, `PromotionId`, `TemplateId`).

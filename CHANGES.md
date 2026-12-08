# Changes

## 0.1.0 (unreleased)

- Initial scaffold: `enrol_donation_intent` table, capabilities, plugin skeleton.
- Donation intent domain logic: locale-aware amount parsing, session-scoped intent reuse, atomic
  stale-intent cleanup.
- Delivery domain logic: idempotent enrolment on payment, self-healing on page visit, scheduled
  redelivery with throttled admin alerts.
- `core_payment` integration (`service_provider`) and student-facing donation amount form.
- Privacy API: `null_provider` for the plugin's own data plus `core_payment` `consumer_provider`
  for `{payments}` rows.
- The minimum donation is rejected when it rounds to zero in the instance currency, amounts are
  stored with that currency's decimals, and a zero donation is refused.
- The student now sees an error message, instead of a silent form reload, when the per-session
  donation attempt limit is reached.
- Restoring a course no longer creates an enabled donation instance that the restoring user could not
  have created by hand: without `enrol/donation:config`, with a payment account not available in the
  course, or with an invalid amount range, the instance is created disabled and without payment
  account. When no role is assignable it is also created disabled (default role) instead of being dropped.

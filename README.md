# enrol_donation

[![CI](https://github.com/ai-2you/moodle-enrol_donation/actions/workflows/ci.yml/badge.svg)](https://github.com/ai-2you/moodle-enrol_donation/actions/workflows/ci.yml)

Donation-based enrolment plugin for Moodle. A student enrols in a course by paying a donation of
an amount they choose, within a minimum and maximum set per course instance. Payments go through
Moodle's core payment subsystem (`core_payment`), so any compatible gateway plugin works. Gateways
in use: the core `paygw_paypal` and the third-party `paygw_stripe`.

Status: pre-release. Not yet listed in the Moodle Plugins directory. See [CHANGES.md](CHANGES.md)
for the state of each release.

## Requirements

- Moodle 4.5 LTS (`requires = 2024100100`). No other versions are supported.
- At least one `paygw_*` gateway plugin installed and enabled under `core_payment`, with a live
  or sandbox account.
- Stripe only: the account must use **one-time** payment mode. Accounts set to subscription mode
  are not supported. The plugin does not check this; configure it in Stripe.

## Installation

1. Copy the plugin to `enrol/donation/` in your Moodle code, or install it from the ZIP through
   *Site administration > Plugins > Install plugins*.
2. Run the upgrade: `php admin/cli/upgrade.php --non-interactive` (or use the web upgrade screen).
3. Enable the enrolment method under *Site administration > Plugins > Enrolments > Manage enrol
   plugins*.
4. Configure at least one payment gateway under *Site administration > Plugins > Payment
   gateways*.

## Configuring a course instance

Add a "Donation" enrolment method to a course. Amount fields, all in the course currency:

| Field | Required | Notes |
|---|---|---|
| Minimum donation (`cost`) | Yes | Must be greater than 0. |
| Suggested donation (`customchar1`) | No | Pre-filled in the form. If set, must be between minimum and maximum. |
| Maximum donation (`customchar2`) | Yes | No default value: it must be filled in. Must be at least the minimum. |
| Support contact (`customchar3`) | No | Shown on the "payment received, enrolment in progress" message. Falls back to `$CFG->supportemail` when empty. |

The maximum is mandatory because an open amount field without a ceiling is a common target for
card testing. See [Security](#security).

To offer a free option next to donations, add a second enrolment method to the same course:
Self enrolment (`enrol_self`) for free access, and Donation (`enrol_donation`) for paid access.

## How it works for students

1. The student opens the course and chooses an amount in the donation form.
2. The plugin validates the amount against the instance limits and shows a summary with the
   payment button.
3. The student pays through the selected gateway.
4. On a successful payment, the plugin enrols the payer and marks the donation as delivered.
5. If enrolment fails for a transient reason, the plugin retries it (see [Operations](#operations)).

The student's payment appears in Moodle's payment records like any other `core_payment` payment.

## Gateway support

| Gateway | Status |
|---|---|
| `paygw_paypal` (core) | Covered by automated CI tests and a manual sandbox checklist. |
| `paygw_stripe` (third party) | Manual test-mode checklist only. Has a known limitation, see below. |

The plugin is gateway-agnostic. Gateway-specific behaviour is outside its control.

## Privacy

The plugin stores no personal data of its own. Each donation record holds the amount, the
instance it belongs to, and the payment link. The payer's identity and payment details are
held by `core_payment`. The plugin implements a Privacy API `null_provider` (for its own data) and
a `consumer_provider` (for `core_payment`).

Deleting a user through the Privacy API removes that user's payment rows in Moodle. Payment
records kept by the gateway are not touched. Each site must confirm its own legal obligations for
keeping financial records. The plugin does not enforce any retention period.

## Security

Please report security issues privately through
[GitHub Security Advisories](https://github.com/ai-2you/moodle-enrol_donation/security/advisories/new),
not in a public issue.

Card testing is the main abuse risk of an open-amount form. The plugin mitigates it with a
mandatory maximum per instance and a non-zero minimum. The main defence is the gateway's fraud
tooling: enable Stripe Radar and PayPal's risk filters.

## Known limitations

1. **`paygw_stripe` can take a payment without enrolling the student (H4).** The webhook does not
   handle `checkout.session.completed`. If the student pays by card and closes the tab before the
   payment is processed, the charge exists in Stripe but not in Moodle, and nothing is enrolled.
   Only manual reconciliation finds it. Upstream issue: (issue pending).
2. As a result of 1, the student may come back and pay again, because Moodle does not see the
   first payment and the form reappears. The support contact is shown to help them.
3. **Two parallel payments for the same intent in Stripe** (two Checkout sessions open at once):
   the second charge is not recorded in Moodle, because `get_payable` rejects an intent that is
   already paid (replay protection). Detectable by reconciliation.
4. Stripe creates one Product and Price per intent. Reuse only happens within the same browser
   session, so these objects accumulate. Archive them manually.
5. An intent is reused for 24 hours per session, but it can be paid until the cleanup task deletes
   it, which happens once it is older than `intentretention` (default and minimum: 30 days).
   Intents with a payment are never deleted automatically.
6. Refunds and chargebacks are not modelled by `core_payment`. Handle them in the gateway
   dashboard and unenrol the student by hand.
7. Surcharges: the amount charged is the donation plus the gateway surcharge.
8. A new donation does not renew an expired or suspended enrolment. A payment on a suspended
   enrolment does not reactivate it.
9. Deleting an instance while a Stripe payment is in flight can leave that payment unrecorded
   (H3).
10. **Fraud and card testing.** An open-amount donation form is a classic target. Enable Stripe
    Radar and PayPal's risk filters. The plugin only provides the minimum and maximum per instance.
11. The Privacy deletion removes payment rows in Moodle. Each organisation must confirm its
    accounting retention duties. The plugin does not impose them, and gateway records are untouched.

## Operations

- **Scheduled task `redeliver_paid_donations`** (every 15 minutes) retries every pending delivery,
  with no retry limit. A student who returns to the course page is enrolled immediately, which
  also repairs failed deliveries. A payment not delivered after 24 hours, or a payment whose payer
  cannot be identified, sends a "Donation delivery alert" notification to administrators and to
  users with `enrol/donation:config`. At most one per 24 hours. Configurable in notification
  preferences.
- **Every deployment runs the upgrade CLI.** Any code change (this plugin, another plugin, or
  core) must be followed by `php admin/cli/upgrade.php --non-interactive` in the same deployment.
  While an upgrade is pending, Moodle suspends the whole site cron, including
  `redeliver_paid_donations`.
- **Rollback is forward only.** Never lower `version.php` after an upgrade has run; Moodle refuses
  with `downgrade_exception`. To revert a behaviour, release a new version that reverts it.
- **Disabling is not pausing.** An enrolment is active only if both the instance and the plugin
  are enabled. Disabling the plugin removes access from students already enrolled. To close a
  campaign, set `enrolenddate` or hide the link. Do not disable.
- **Do not uninstall and reinstall on a database with payments.** Intent IDs restart and collide
  with old `payments` rows and with Stripe's cached Product and Price objects. If unavoidable, start
  the sequence above `MAX(payments.itemid)` where `component = 'enrol_donation'`.
- **Reimporting Moodle core** (as in commit `691f3c73`): exclude `enrol/donation/` and any
  third-party plugin from the replacement, or the subtree is lost.
- **Reconcile payments regularly, for both gateways.** Compare the PayPal dashboard and the Stripe
  dashboard, each against the Moodle payment report. Donors choose their gateway, so the
  reconciliation is required for both, not only Stripe. Enable gateway email receipts.
- **Refunds and chargebacks** are handled in the gateway dashboard. Unenrol the student manually
  afterwards.

### Release verification

Run before each release, using Stripe test mode with `stripe listen`:

0. Stripe account in **one-time** mode (not subscription). Record the `paygw_stripe` version.
1. Test card succeeds: student enrolled, one `payments` row, `timedelivered > 0`.
2. Same amount resubmitted in the same session within 24 hours: same intent, no new Product.
3. Asynchronous method (SEPA test): the webhook delivers after confirmation.
4. Test card succeeds, then close the tab before `process.php`: check whether limitation 1 still
   happens. Update the limitations if upstream has fixed it.
5. Replay: pay an already-paid intent again (direct call or second tab). Expected: rejected by
   `get_payable`.
6. PayPal sandbox: full payment, then close the tab before approval. Expected: no charge (H5).

Record the results in [CHANGES.md](CHANGES.md).

## Development

This plugin is developed inside a full Moodle 4.5 checkout, under `enrol/donation/`, using the
Docker stack at the repository root. The development override bind-mounts this directory into the
container, so changes apply without rebuilding the image:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d
```

The Stripe gateway is mounted from `PAYGW_STRIPE_DIR`, which defaults to a relative path in
`docker-compose.dev.yml`. Set it if your checkout is elsewhere.

After changing `db/install.xml` on a fresh (never-deployed) install, reinstall the plugin rather
than writing an upgrade step. `db/install.xml` is frozen once a version has been deployed to a
persistent environment (staging or production). From then on, schema changes go through
`db/upgrade.php`.

## Support

Open an issue in the [issue tracker](https://github.com/ai-2you/moodle-enrol_donation/issues).
Check [CHANGES.md](CHANGES.md) and the known limitations first.

## License

GPL v3 or later. See [LICENSE](LICENSE).

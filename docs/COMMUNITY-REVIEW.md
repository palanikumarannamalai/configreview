# Review ConfigReview with fictional data

This guide is for administrators and developers who want to evaluate an assessment
before granting any access to Microsoft services. No tenant, subscription, credentials,
administrator role or PowerShell collector execution is needed for this exercise.

The exercise uses the repository's Contoso, Contoso follow-up and Fabrikam fixtures.
They are fictional environments. Their findings are not evidence about your organisation.

## Prepare the local tools

Use Node.js 22.22 or later and npm. Dependency installation requires internet access;
the assessment exercise itself reads committed fixtures and writes local reports.
Do not upload customer evidence or enter tenant credentials.

```sh
git clone https://github.com/palanikumarannamalai/configreview.git
cd configreview
git rev-parse HEAD
npm ci
npm run demo:offline
```

Keep the commit printed by `git rev-parse HEAD` with your review. The command builds
the TypeScript assessment packages and runs the existing demonstration. It skips the
web-interface build and does not start the hosted service or a local HTTP server.
It writes generated files under the ignored `out/demo` directory.

For the dashboard, the separate `npm run build` and `npm start` path is still required.
If installation or compilation fails, report that failure before judging the engine.
Do not delete your lockfile or disable security controls as a first troubleshooting step.

## Review one complete evidence chain

Allow about 30 minutes. Open these generated files locally:

- `out/demo/contoso-report.html` and `contoso-report.json`
- `out/demo/contoso-followup-report.html` and `contoso-followup-report.json`
- `out/demo/fabrikam-report.html` and `fabrikam-report.json`

1. Confirm the terminal reports verified package integrity for each fictional environment.
2. Select one finding and record its control ID. Find its observation, remediation,
   verification and rollback guidance in the report. Ask whether the evidence actually
   supports its status and whether you could follow the instructions.
3. Inspect a `NOT_ASSESSED` result. Check that absent evidence has not become `PASS`.
   Fabrikam deliberately contains less evidence than Contoso.
4. Compare the Contoso and follow-up results. Read the terminal's resolved, new and changed
   findings. An overall improvement can coexist with new findings; it is not an all-clear.
5. Compare one control's guidance with its linked authoritative documentation. A synthetic
   test can demonstrate engine behaviour but cannot confirm a live product or licence claim.

Control totals can change with the library. Do not use a fixed finding count or a green
build as the acceptance criterion for a security assessment.

## Report something another person can reproduce

For an incorrect finding, use the repository's **Incorrect finding** issue form. For
documentation or accessibility feedback, open an issue with the following fields:

```text
Commit reviewed:
Node/npm versions and operating system:
Fixture: contoso / contoso-followup / fabrikam
Control ID, report section or documentation path:
Steps to reproduce using committed fictional fixtures:
Expected result and supporting public reference:
Actual result:
Suggested correction, if known:
```

Never attach real assessment packages, reports, identifiers, tokens, private configuration
or customer screenshots. Reproduce with the committed fixtures. Check stack traces for
local usernames and paths before sharing them. Follow [SECURITY.md](../SECURITY.md) for a
suspected vulnerability instead of posting exploit or secret details publicly.

## Boundaries of the result

Completing this exercise means you reviewed a reproducible fictional-data pipeline. It
does not validate Microsoft consent, live collection, tenant coverage, production safety
or a remediation against a real environment. Live tests need separate authorisation and
the permissions and limitations in [ONLINE-CONNECTORS.md](ONLINE-CONNECTORS.md).

The maintainer can use concrete feedback to improve the project. The existence of this
guide is not a claim that independent testers have completed it or endorsed the tool.

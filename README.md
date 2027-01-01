# Hamb License 1.0

**BSD 3-Clause + Attribution + No Major Commercial + Hard-Fork Notice**

A source-available license for Hamb projects (first used by [NimbleChonk](https://github.com/hamb1y/nimblechonk)).

## What it allows

- Use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the work.
- Free **internal use** in any organization — including development, testing, accounting, analytics, and research.
- Free commercial offerings for individuals and organizations below the threshold, **unless** the product's primary purpose is serving an LLM through the work (for example, hosted inference/API access).

## What it adds on top of BSD 3-Clause

1. **Attribution** — retain notices and give reasonable credit to the project and its copyright holders; identify material modifications.
2. **No Major Commercial Use** — a separate commercial license is required if either:
   - you and your affiliates had annual gross revenue of **US$100,000,000 or more** in the last fiscal year (or trailing 12 months), or
   - your commercial offering's **primary purpose** is providing access to an LLM served by the work or a derivative (hosted inference/API).
3. **Hard-Fork Notice** — if you publish a separate modified fork, notify the licensor within 30 days with the fork's name/location, a description of material changes, and the upstream commit/version. No approval is required; the notice is informational.
4. **No endorsement / trademark grant** — factual attribution is allowed, but the names and logos may not imply endorsement.

Third-party components (such as ChonkStream's MIT-licensed code, fonts, and vendored libraries) stay under their own licenses.

## Identifier

This is a custom source-available license, not an OSI-approved open-source license and not SPDX-standard. For SPDX tooling use:

```
LicenseRef-Hamb-1.0
```

## Files

- [`LICENSE`](LICENSE) — full license text. Include it (and the project's `NOTICE` file) with distributions.

## Commercial licensing

Open an issue or contact the licensor via [@hamb1y](https://github.com/hamb1y) to obtain a separate commercial license.

## Proposed version 1.1

[Read the 1.1 draft](drafts/Hamb-1.1.txt). The published version above remains 1.0.
The draft does not change the license of any existing release.

### How the draft would apply

| Scenario | Result under the draft |
| --- | --- |
| A company with $150 million in group revenue runs an internal coding assistant for staff. | Allowed for internal use. |
| A startup sells an inference API powered by the Work. | Requires a separate license from the start, regardless of revenue. |
| A $5 million group sells accounting software with an incidental summarization feature. | Allowed if model access is not the primary purpose and no separately offered feature triggers section 3.2(b). |
| The same group reaches exactly $100 million under section 3.3. | Existing eligible offerings get a one-time 90-day transition. New offerings get no transition. |
| A developer publishes a renamed, modified project for free. | Retain notices, credit upstream, describe changes and send the fork notice within 72 hours of first offering it as an independent project. No approval needed. |
| Someone uses only separately licensed upstream material. | Its own license terms govern. |

### Before adopting 1.1

- Identify the copyright holders, covered project and release, attribution name, upstream URL and a working notice contact in the release materials. Provide a private contact for confidential notices.
- Check that you can license each contribution. Keep third-party licenses and notices with the release. For example, [nimblechonk's NOTICE](https://github.com/hamb1y/nimblechonk/blob/main/NOTICE) identifies MIT material from ChonkStream and a separate BSD contribution.
- If adopted, ship the final text with the covered release, update its NOTICE and license metadata together, and give the new version its own identifier. Keep 1.0 available for earlier releases.

### U.S. and international scope of the draft

Section 2 follows the [U.S. Copyright Act](https://www.copyright.gov/title17/92chap1.html)
and covers corresponding rights abroad. Section 9 leaves mandatory local rules
intact. The [Berne Convention](https://www.wipo.int/treaties/en/ip/berne/)
provides an international framework. The law applicable to a particular
copyright claim still matters.

For hosted inference, distinguish copying the software into a deployment
image from operating the service. The former can require copyright permission.
The latter may depend on an enforceable agreement. For commercial onboarding,
show the terms before acceptance, obtain affirmative agreement from an
authorized representative and keep the accepted version and date.
See [MDY Industries v. Blizzard, Ninth Circuit](https://cdn.ca9.uscourts.gov/datastore/opinions/2011/02/17/09-15932.pdf)
for the distinction between contract and copyright claims.

### Forks and contributions under the 1.1 draft

A public fork for testing a patch needs no notice, even if upstream declines the patch. If you later publish it as an independently maintained package, the 72-hour clock starts then. The separate 30-day cure period under Section 7 begins on receipt of written notice of a material breach.

### README notice for projects adopting 1.1

Place this notice next to the project's pull request instructions before accepting contributions under 1.1. Replace the owner name if needed and link Section 10 to the project's license. Earlier contributions keep their original terms.

> **Before you submit a pull request**
>
> You keep your copyright. By submitting a pull request to this repository for inclusion, you grant the project owner (@hamb1y) permission to use, modify, distribute and relicense your contribution under any future terms, including commercial and proprietary licenses, without further approval or payment. You confirm you have authority to grant these rights. Identify any third-party material and its license in the PR. See [Section 10 of the Hamb License 1.1](drafts/Hamb-1.1.txt).

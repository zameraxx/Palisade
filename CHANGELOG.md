# Changelog

*Versions 2.1–2.3.2 were developed on two parallel branches — one adding capability, one
preparing the public release — merged at 2.4. Entries below are ordered by content.*

## 2.6 — HW/SW baseline listings

Documented hardware/software baselines now ingest alongside scans and land in the same
picture as scan evidence and threat intel. Previously the three data sources could not
appear in one report at all.

- **Listing ingestion** — `.xlsx` / CSV / TSV baselines drop onto the same zone as scans.
  Columns map by name through a new `listingAliases` config block (same machinery as
  `intelAliases`: case- and punctuation-insensitive, longest phrase first, header row
  located by scoring past title banners). Duplicate headers — two `Description` columns —
  merge rather than one silently winning.
- The **HW-vs-SW discriminator** is honored when a column names it, auto-detected from
  cell values when the column is unnamed (commonly an untitled column A), and falls back
  to a per-row heuristic when absent entirely.
- Workbooks route **per worksheet**, so one file carrying both a threat-intel sheet and a
  baseline listing lands correctly. Tenable exports are never mistaken for either.
- **Merge policy is conservative.** Listings fill what a scan cannot see — manufacturer,
  model, serial, location, facility, CI/rack, drawing, interconnect diagrams — and never
  overwrite scan evidence or manual edits. Disagreements surface as **flagged conflicts**
  in a mapping report on the Assets tab instead of being resolved silently.
- Every asset and software row is **provenance-tagged** `scan` / `listing` / `both` /
  `manual`, shown as a pill, carried through duplicate consolidation, and written into
  every relevant export.
- **Software baseline reconciliation** on the Recon tab and in `Asset_Reconciliation.csv`:
  version drift (installed off the documented baseline), detected-but-not-listed
  (unauthorized-software candidates), and listed-but-never-confirmed (usually an
  uncredentialed or out-of-scope host, not a clean result).
- **Listing software joins the threat-intel watchlist.** A weaponized CVE against a product
  that is documented in the baseline but never scanned now surfaces as a **blind spot** —
  no evidence either way — rather than being invisible. This is the case the tool could not
  previously express, and the demo dataset now exercises it.
- Four new **readiness gates** on listing conflicts, version drift, undocumented software,
  and unconfirmed listed software; an amber nudge appears when scans are loaded but no
  listing is.
- `eMASS_Hardware_Baseline.csv` now draws from the **merged asset inventory** rather than
  scan hosts alone, so assets that exist on paper but never scan make it into the baseline,
  with manufacturer/model/serial/location/facility/CI columns filled. Both eMASS exports
  carry per-row provenance in Comments.
- Asset inventory gains Facility, CI/Rack, Drawing, and Interconnect Diagrams columns.

## 2.5 — remediation grouping

- **Vulnerabilities → Remediation Plan** (new default view): findings are resolved to the
  action that closes them and ranked by the risk each action retires, with the single
  highest-value action stated above the table. Fifty Google Chrome findings become one
  upgrade to the highest version any of them demands — not fifty separate problems.
- **Vulnerabilities → Software Summary**: one row per product, answering which software
  actually drives the enclave's exposure. A product showing several fixes needs several
  patches; different platforms and major versions genuinely differ.
- Findings are grouped only on a real signal in the scan data — a vendor advisory
  (RHSA/USN/DSA/ALAS/APSB/MFSA/VMSA/cisco-sa/…), a Microsoft KB, or a version threshold.
  Anything unrecognised keeps its own group and is marked **unparsed** rather than folded
  into a plausible-looking neighbour: under-merging costs a longer list, over-merging tells
  an ISSM that a patch closes findings it does not. A solution listing several KBs is
  treated as ambiguous and not pinned to any one of them.
- New **Export remediation plan .csv** — the ranked action list with findings closed,
  hosts affected, exploitable and overdue counts, intel tier, and grouping confidence.
- Vulnerability report and detail exports gain **Product** and **Recommended Fix** columns.
  The POA&M draft's eMASS column layout is unchanged — its fix guidance rides in the
  existing Comments cell.
- Leadership lens *"low-hanging fruit"* is now populated on scan evidence alone. It
  previously required a threat-intel sheet, which left the one lens a scan can answer by
  itself empty on scan-only datasets.
- Filtering now also matches the resolved product and fix, so `chrome` finds the RHEL
  `firefox`-style rows whose plugin title never spells the product out.
- Detection Config gains `remedyWeights` (what the plan ranks on — an enclave tasked only
  on Critical/High can zero the lower severities) and `productAliases` (merges the several
  ways scanners name one product, for the Software Summary view only). Both are added to
  existing sessions and profiles automatically on load.

## 2.4 — first public release

- Renamed to **Palisade**. The tool is not tied to any one scanner deployment or organization,
  and the old name implied both.
- Combines the 2.1–2.3.2 capability line with the public-release preparation: sanitization,
  generalized session-identifier matching, terminology (Tenable-first; ACAS retained where it
  correctly names the DoD program), and demo data moved to RFC 5737 documentation addresses.
- Session compatibility is preserved: session files written by every prior version, under
  every prior tool name, still load — as sessions and as baselines.
- Documentation rewritten for a general audience; DoD-specific outputs are now described as
  individual exports rather than the framing of the whole tool.

## 2.3.2

- Asset detail drawer: click any host name or IP anywhere for a consolidated view of that
  machine — identity, scan provenance, findings, STIG results, accounts, software, ports —
  plus a one-click asset report export.
- Trend & burndown: one metrics point per assessment cycle, with burndown charts, a movement
  table, and retroactive history rebuilt from previously saved session files.
- Setting a baseline records a trend point automatically.

## 2.3.1

- Detection patterns support regular expressions (`re:` prefix) alongside plain substrings.
  Fixes silent match failures for products scanners report with variable tokens mid-string —
  Red Hat Enterprise Linux, Windows Server, and ESXi were affected in both STIG applicability
  and end-of-support detection.

## 2.3

- SCC XCCDF result ingestion (namespace-tolerant), STIG Viewer `.ckl` and `.cklb` checklist
  ingestion, and `.zip` handling for both.
- STIG Compliance tab: per-host/per-STIG scoring with a stated definition, filterable rule
  detail, and coverage reconciliation against the applicability matrix — surfacing STIGs
  applicable but never assessed.
- Four new exports including a STIG POA&M draft grouped by weakness across hosts.

## 2.2

- Six analysis views over one shared filter: vulnerability summary, IP summary, detail list,
  port summary, plugin family, subnet summary; per-host drill-down.
- Remediation aging from patch publication against configurable windows.
- Scan Health tab: credentialed-check verification, scan policy, plugin feed age, per host —
  parsed from the scan's own record of itself.

## 2.1

- Account audit: users, groups, and account-state flags from credentialed enumeration, with
  dormant, stale-password, and default-account exceptions per host.
- Vulnerability capture widened to all severity-rated findings, not only CVE-bearing ones;
  POA&M draft export with evidence fields prefilled and decision fields left blank.
- Selectable threat-intel score source — the built-in blend, any mapped field, or any unmapped
  numeric column a sheet carried, discovered from the data rather than hardcoded.
- Leadership lens reports: quick strikes, low-hanging fruit, engineering campaigns, and
  modernization, with grouped actions, inline charts, a self-contained HTML report, a
  plain-text executive summary, and an AI prompt package.

## 2.0

- Refreshed UI, first-run onboarding wizard, per-tab plain-language help, searchable glossary
- Live readiness meter — a pre-delivery QC score with specific gaps called out
- Demo dataset: six synthetic hosts that exercise the real engine
- Threat-intel ingestion and fusion with scan findings for prioritization
- Environment profiles: export settings and detection config (never scan data)

## 1.7.1

- STIG version fields no longer ship pre-populated. They were stale defaults carried from an
  earlier build; a wrong version passes validation silently while a blank one is caught by the
  readiness gate. Fill from the current DISA quarterly release.

## 1.7

- Approval workflow: status, approver, date, reference per product; optional version pinning
- Approval round-trip via review sheet export and import
- Change findings tiered by severity; unapproved installs and removed security tooling escalate
- End-of-support detection with maintainable date table
- Control mappings embedded in export headers, plus a Control Mapping tab
- OS package manifest as a separate export

## 1.6

- Consolidates duplicate software rows (same product with and without a version)
- Flags ambiguous duplicates rather than guessing
- Parses RHEL `rpm -qa` output; OS packages typed separately and excluded by default
- Filters bare product GUIDs

## 1.5

- Asset Inventory tab with scan-derived and manual fields
- MAC address capture from scan data
- Manual entry for assets that exist but do not scan

## 1.4

- Fixed bullet-prefix duplication in software parsing
- Ephemeral port filter for PPSM
- Vendor, type, and device inference rules expanded
- eMASS-shaped baseline exports

## 1.3

- Change detection against a prior session baseline
- Asset reconciliation
- Pre-delivery readiness check
- Export All
- Fixed host key truncation for IP-only hosts; merge hosts by IP

## 1.2

- Software Listing tab

## 1.1

- Auto-activating STIG catalog
- Unmapped software review

## 1.0

- Initial release: STIG applicability matrix and PPSM matrix

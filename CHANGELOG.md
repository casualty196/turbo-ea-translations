# Changelog – Dutch (nl-NL) language pack for Turbo EA

All notable changes to the Dutch (nl-NL) language pack are documented here.
Each version matches the Turbo EA version the pack was exported from.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Installing the pack

**Recommended:** in Turbo EA, go to **Admin → Settings → General → Community
languages** and install Dutch (nl-NL) from there. Turbo EA fetches the most
recent version of the pack automatically.

**Not recommended:** download the `pack.json` of an older
[release](https://github.com/casualty196/turbo-ea-translations/releases) and import it manually under **Admin → Settings →
General → Custom Languages → Import language pack**.

## [2.229.0] – 2026-12-02

Organization links on BPMN pools and lanes.

### Added
- 14 strings in `bpm` for organization links on pools and lanes: the
  "Pools and lanes" section in the Process Flow tab, labels for unnamed pools
  and lanes, inheritance hints (`inherited.*`), the lane organization picker in
  the modeler, and the element types *pool* and *lane*.

### Changed
- 4 strings in `bpm` whose English source text changed
  (`flowTab.organizationLinkNote`, `flowTab.organizationTooltip`,
  `reports.noDataLinkOrganizations`, `reports.processOrganizationSubtitle`).
- Terminology: "organisatiekoppelingen" instead of "organisatielinks",
  consistent with "koppelen" elsewhere in the app.
- Style: card types are lowercase mid-sentence ("organisaties"); "naast"
  instead of the literal "bovenop" (*on top of*); "weergegeven" instead of
  "gevisualiseerd".
- The BPMN terms *pool* and *lane* stay in English.

### Stats
- 7974/7974 interface strings plus 447 metamodel labels (8421 in total);
  94.6% translated, 432 identical to English.
- `check_pack.py`: valid, 0 problems.

## [2.228.0] – 2026-12-01

Nightly recalculation and date functions in Calculations.

### Added
- 17 strings in `admin` → Calculations:
  - 4 for the nightly recalculation option;
  - 9 for the new date functions (`TODAY()`, days between, year, month, day,
    earliest, latest …);
  - 3 for lifecycle dates in formulas;
  - 1 security-log field label.

### Changed
- None. Formula identifiers (`TODAY()`, `plan`, `phaseIn`, `active`,
  `phaseOut`, `endOfLife`) stay in English.

### Stats
- 7960/7960 interface strings plus 447 metamodel labels (8407 in total);
  94.6% translated, 430 identical to English.
- `check_pack.py`: valid, 0 problems.

## [2.226.0] – 2026-12-01

First release of the Dutch language pack, followed the same day by a style
revision (neutral form of address).

### Added
- Complete Dutch translation: 7943/7943 interface strings and 447 metamodel
  labels (8390 in total); 94.6% translated, 430 identical to English
  (product names, common EA terms such as *capability*, ArchiMate and TOGAF
  terms).

### Changed (style revision, 252 strings)
- Direct address ("je/jouw") made neutral in administration and configuration
  texts, short labels, error messages and confirmation questions
  ("Kaart verwijderen?").
- "je" kept where a text is about the user personally: sign-in and password,
  own workspace, own state ("Je volgt deze kaart"), personal access messages,
  own input and decisions.
- Never the formal "u".
- Singular "ze/haar" for things replaced by the noun ("de kaart",
  "het document").

### Stats
- `check_pack.py`: valid, 0 problems.

[2.229.0]: https://github.com/casualty196/turbo-ea-translations/releases/tag/nl-NL-2.229.0
[2.228.0]: https://github.com/casualty196/turbo-ea-translations/releases/tag/nl-NL-2.228.0
[2.226.0]: https://github.com/casualty196/turbo-ea-translations/releases/tag/nl-NL-2.226.0

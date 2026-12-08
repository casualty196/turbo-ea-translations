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

## [2.233.0] – 2026-12-08

ArchiMate notation and new dashboard charts.

### Added
- 111 strings in `common`: ArchiMate elements, layers and relationships, and
  the new dashboard charts (bubble, calendar heatmap, radar, area, stacked
  bars) with their settings and presets.
- 37 strings in `admin`: ArchiMate element and relationship per card type and
  relation type in the metamodel, applying ArchiMate colours and restoring the
  default colours, recalculation messages in Calculations, security-log fields.
- 27 strings in `diagrams`: applying and updating ArchiMate notation in the
  diagram editor, notation choice for new diagrams.
- 3 strings in `inventory` (import of archived cards) and 3 in `reports`
  (notation choice for dependency diagrams).

### Changed
- None in existing strings. 25 of the new strings were revised before release:
  - *measure* is "maatstaf", as in the existing dashboard settings;
  - *mapping* is "koppeling", so it does not clash with the ArchiMate
    relationship *Assignment* ("Toewijzing");
  - ArchiMate *Serving* is "Gebruik"; *Flow* stays "Flow", as elsewhere in the
    app;
  - "kaart- en relatietypes", "datakwaliteit", "Beveiligings- en beheerlog"
    and "de module Diagrammen", matching existing strings;
  - neutral form of address in system explanations ("Dit kan in één stap
    ongedaan worden gemaakt").
- ArchiMate element names are in Dutch, matching the Dutch card types of the
  metamodel; common EA terms (*Capability*, *Deliverable*, *Resource*,
  *Stakeholder*, *Plateau*, *Triggering*) stay in English.

### Stats
- 8174/8174 interface strings plus 447 metamodel labels (8621 in total);
  94.5% translated, 446 identical to English.
- `check_pack.py`: valid, 0 problems.

## [2.230.0] – 2026-12-04

Stakeholder filters on web portals and in the inventory.

### Added
- 10 strings in `admin`: stakeholder filters and the Observer preset on web
  portals, security-log value.
- 7 strings in `inventory`: stakeholder filter states and column hints.
- 2 strings in `reports`: stakeholders in the portfolio report.

### Changed
- None in existing strings. Terminology in the new strings, consistent with
  the rest of the pack: the Observer role is "Volger" (as in the metamodel),
  *permission* is "recht" (not "machtiging"), "kaarttypes" (not "kaarttypen"),
  "niet meer" (not "niet langer").

### Stats
- 7993/7993 interface strings plus 447 metamodel labels (8440 in total);
  94.6% translated, 434 identical to English.
- `check_pack.py`: valid, 0 problems.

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

[2.233.0]: https://github.com/casualty196/turbo-ea-translations/releases/tag/nl-NL-2.233.0
[2.230.0]: https://github.com/casualty196/turbo-ea-translations/releases/tag/nl-NL-2.230.0
[2.229.0]: https://github.com/casualty196/turbo-ea-translations/releases/tag/nl-NL-2.229.0
[2.228.0]: https://github.com/casualty196/turbo-ea-translations/releases/tag/nl-NL-2.228.0
[2.226.0]: https://github.com/casualty196/turbo-ea-translations/releases/tag/nl-NL-2.226.0

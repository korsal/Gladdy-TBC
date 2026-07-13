# Changelog

All notable changes to this MoP Classic continuation fork of Gladdy are listed
here. This fork tracks upstream [XiconQoo/Gladdy-TBC](https://github.com/XiconQoo/Gladdy-TBC)
and adds Mists of Pandaria Classic (5.5.4) compatibility.

## [2.72-mop.2] - 2026-07-13
### Added
- Mists of Pandaria Classic (5.5.4) support, interface `50504`.

### Fixed
- `bad argument #3 to 'SetFont'` errors across modules (Health Bar, Power Bar,
  Targets, Castbar, Diminishings). MoP's `SetFont` rejects invalid outline flags
  (boolean `false` from disabled toggles, `"NONE"` from a dropdown); a single
  `FontString:SetFont` sanitizer now coerces invalid flags to `""` (no outline)
  while valid flags pass through unchanged.
- `attempt to perform arithmetic on 'CASTING_BAR_ALPHA_STEP'`: the global
  constant no longer exists in MoP Classic; it now falls back to Blizzard's
  original value (`0.05`).
- Interrupt announcements crashing on `GetSchoolString(nil)`: the school guard
  now checks `type(extraSpellSchool) == "number"` so the channeled-interrupt path
  (which can pass a nil school) keeps the spell name as the fallback instead of
  erroring.
- Castbar channel handler: fixed a copy-paste typo in the `CastEventsFunc` alias
  that keyed `UNIT_SPELLCAST_CHANNEL_UPDATE` instead of
  `UNIT_SPELLCAST_NOT_INTERRUPTIBLE`, which left `NOT_INTERRUPTIBLE` unregistered
  and clobbered the real `CHANNEL_UPDATE` handler.
- Version check no longer shows a false "your version is outdated" warning
  between players running the same version (a float rounding difference made
  two identical `2.72` clients warn each other).

### Notes
- Based on upstream Gladdy `2.72-Release`. All other clients (TBC, WotLK, Cata)
  are unchanged; this release ships the MoP build only.

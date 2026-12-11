# data-syntax-open-dock

Data syntax for Open Dock — a warehouse's dock appointment schedule.

Carries the facility (`warehouse`), its docks in display order (`docks`) and the
appointments in the fetched window (`appointments`), plus the source's own
display configuration in `options`.

`options` also carries how the facility shows appointments in Open Dock:
`timeFormat` ("12h"/"24h"), `referenceNumberLabel` (null when the facility hides
reference numbers) and `tileFields`, its Custom Appointments Grid fields in
order (null when it has none). Appointments carry `tags` and, once arrived,
`arrivalDate` / `arrivalTime`. All of these are optional, so payloads from
older sources stay valid.

`status`, `type` and `direction` are Open Dock's own enum values verbatim. Note
that the RESERVED entry in Open Dock's own legend is `type: "Reserve"`, not a
status.

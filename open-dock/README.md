# data-syntax-open-dock

Data syntax for Open Dock — a warehouse's dock appointment schedule.

Carries the facility (`warehouse`), its docks in display order (`docks`) and the
appointments in the fetched window (`appointments`), plus the source's own
display configuration in `options`.

`status`, `type` and `direction` are Open Dock's own enum values verbatim. Note
that the RESERVED entry in Open Dock's own legend is `type: "Reserve"`, not a
status.

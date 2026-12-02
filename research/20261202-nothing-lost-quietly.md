# 20261202 - Nothing Lost Quietly

## What I did

**Cleared the open list from 24.11.** Template leftovers fixed (engine #34), the Bohlenweg added to the demo with its picture, and the link matcher repaired (#35): a name is linked only as a word of its own, and no page links to itself.

**Gave waypoints names and kinds.** A waypoint is a place, a named point on the map or a bare point (#36); eight place names got their real umlauts.

**Asked how places that lie only on a way become visible with the heroes.** Decided: every waypoint belongs to an event, and that event's heroes travelled it (#37). A script distributed the campaign's 1042 waypoints; I checked the special cases in the XML.

**Saw `waypointsOutsideEvents` in the review.** It became an XML schema that the engine checks while reading (#38). The schema found 25 references to names no list knew; they are corrected or entered.

## Craft

- **Analyse the data before choosing the model.** 80 % of the waypoints already lay on the way to an event. That decided "every waypoint in an event" over a mixed list of events and waypoints.
- **JAXB drops what it does not know, without a word.** The schema found 25 references into nothing — Ohm Follker alone in 37 events — plus `wiki=` instead of `wikiPage=` and a `hide=` the engine never read. All of it had been lost quietly for years.
- **A rule that must always hold belongs in the parser, not in the model.** A field that exists only to refuse wrong data was the sign.
- **An independent recheck has to know who else writes.** It flagged four files as deviating; they were my own corrections by hand, not errors of the script.

## Leadership Model

- The field `waypointsOutsideEvents` sounded like an error check for the XML. Such a check belongs directly in the schema, where editors and validators can use it too.
- I corrected a few lines by hand, then decided to leave the rest for later and do it differently: I took the proposed distribution of the waypoints over as it was, because I will proofread the data anyway, and I have another solution for the map in mind.

## Other Learnings

- Data must be checked to keep its quality.

## Open Questions

- The map: connect to avesmaps.de, or use it — still to evaluate.

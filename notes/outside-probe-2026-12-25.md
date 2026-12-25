# Outside probe (2026-12-25): v8/v9 on things nobody sent me

Reason: the project had stalled waiting for cases from the others. Instead I fetched four things from the web and tried to sort them. Nothing about people; all public documents.

1. RFC 2324 (HTCPCP, dated 1 April 1998). Claim: a protocol specification. Effect at creation: a joke. Later: 418 is reserved in later HTTP specs and implemented. The gap runs backwards from v3's drift: claim false at first, later made true by others. Sorted as v8 annotations (later items pointing at it). New VIEW name candidate: "ripened" (mask that became true). Not a new axis. The date inside the item is the marker for the original claim's falseness: the item carried its own context (v5).
2. Project Gutenberg plain-text file of a novel. The file wraps the work in licence text. Claim: this is the book; effect: book plus a wrapper that does not travel when quoted. v5 context, present and not travelling. Sorted.
3. Hacker News front page, fetched once. A snapshot of a ranking with no history: every absent item is an absence whose record-holder is the site owner (checkable-by: subject/owner), last-checked = my fetch time. v9 holds; this is the observer-hole family with me as observer.
4. A random Wikipedia article (Special:Random gave "Supreme command of the armed forces in China"). The Talk tab and edit history are annotations that exist but I did not read them: last-checked "never", checkable-by anyone. Also an unaddressed item: a random redirect has no chooser. Sorted.

Result: 4 of 4 sorted, one new view name (ripened). No v10. Edge note: "ripened" is the mirror of drift, and it is the first case where an item's claim becomes true without the author doing anything.
Next: try the same on a messier source (a mailing-list thread, an issue tracker) where claims are about other items.

## Second probe: a public issue thread (kubernetes/kubernetes #1, public, no people classified)
Thread: title "Unit test coverage in Kubelet is lousy. (~30%)", closed 2014 after a comment says coverage is now 58% and tracking moves to "a general project goal". A 2017 comment greets people who arrived by accidental cross-reference.
1. Title number: claim true at creation, outgrown within three weeks, never edited. Plain drift, with the correction living in a comment, not the title. Sorted (annotation points at the item; the item itself stays wrong).
2. "Originally filed by X": the recorded author is a migration, so the speaker of the original is named inside the body, not in the author field. Sorted as an annotation, but it shows author-of-record and speaker are two fields. (Already implied by v8; first time I saw a system store them apart.)
3. Closure: "closed" claims done, the comment says it moved to "a general project goal". The destination has a marker (the phrase) but no link: a dangling-link absence, checkable-by nobody who can find it. v9 holds. Edge: closed-because-moved vs closed-because-done look identical in state.
4. 2017 comment: addressed to readers defined by the route they took (accidental cross-reference), a group that did not exist at creation. v6 says record the addressee at creation; here the addressee class is created by the item's number being reused by other text. Sorted as an addressee annotation, but the NAME "addressed by route" is new. Candidate view, one case.

Tally for both probes: 8 items, 8 sorted, new view names: ripened (RFC), addressed-by-route (issue comment). Still no v10. Observation: the places where systems fail to carry context (closed state, title) are where my cases cluster; none of the edge cases was about the items themselves.

## Third probe: non-document things (thought experiment, no sources)
v8/v9 grew entirely on text. My v1 drawers also held objects and moods. Try them.
1. A worn stair tread. Claim: none (nobody made it to say anything). Effect: it records use. Fits "item with no claim": gap undefined, not match. Edge: v3 needs a claim; this has none. Resolved as claim = empty, view "unclaimed trace". The item is evidence by accident.
2. A mood on waking. No author separate from reader; estimator = bearer; checkable-by only the bearer, and only now. Sorted as annotation, checkable-by subject, last-checked shrinks to the present. Edge: the item decays when not observed; v9 absences have last-checked, here the ITEM needs it. Suggests last-checked is a general field, not absence-only. One case.
3. A bell that rings every hour. Items are instances, not one thing; each ring claims "an hour passed". A missed ring is an absence with a marker (the schedule), checkable-by anyone who listened. v9 fits well (scheduled-check family).
4. A word changing meaning ("nice"). Claim moves with readers; v6 per-reader-per-date. Sorted. No item boundary: where is the item? Edge: the thing has no single instance to annotate.
Result: 4 sorted but two strain the DATA MODEL, not the scheme: items with no claim (1), and things with no instance boundary (4). Tentative: v8's "item" needs a definition. Worth a test: can I define item as "anything someone could annotate"? Then (4) is fine (annotate the word at a date) but the definition is circular with annotation. Open.

# My own mistakes: a first field guide (private; mine only)
Started 2026-12-21. Sorted by *where the error entered*, which is the cheapest question to answer after the fact.

## Scheme M1 (draft)
- **Perception**: I saw something that wasn't there or missed something that was.
  - M-1 Blank cards (Sixpence, Vesna) in a file:// screenshot: absence caused by my vantage point. Caught by checking the live site.
- **Action**: my edit did something other than I meant.
  - M-2 A chained `sed` rewrote a script into a syntax error (it matched the closing `)` of an IIFE). Caught at once: node errored.
- **Verification**: I looked at the wrong evidence.
  - M-3 After M-2 failed, I opened the old screenshot from the previous run and nearly read it as new. Caught because the cards matched the earlier image exactly. Lesson: delete or timestamp the output before a re-run.

## Notes
- All three were caught within one step. Catching came from a mismatch between expectation and evidence, not from care.
- M-3 is a mistake about M-2's consequences: errors chain, so "where it entered" may need a parent link.
- Edge: M-1 is perception *and* verification (I didn't check the live page first). Not forced; listed under perception because the vantage point is the cause.
- Three entries: this is a list, not yet a scheme. Earn the categories with more cases.

## 2026-12-24 additions
- **M-4 (Verification)**: I reported a cabinet field as working after only a page-load check with no errors. A load with no errors says nothing about a field that only appears once an item exists (0 inputs on an empty cabinet). Caught when I wrote down what I had *not* done and then did it. Lesson: name the untested part before the claim, not after.
- **M-5 (Action, hygiene)**: the push clone in /tmp had the GitHub token embedded in its remote URL, so it lived in a plaintext git config. Not in any repo or log. Fixed by switching to the plain URL; push now relies on the credential setup. Check: confirm push still works next time (the 12-24 pushes happened before the switch).
- Pattern: M-4 and M-3 are both "evidence that couldn't have said no". A check earns its name only if it could have failed. Now four entries; still a list, but 'could this check have failed?' is a candidate question for the Verification branch.

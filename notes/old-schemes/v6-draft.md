# v6 draft: the item is fixed, the reader moves (2026-12-21g)
Why v5 broke: three cases in one minute, all about time and addressee, not label.
- Dabney: private -> published only after the named person says yes (dated); must also allow "withdrawn". Text shown = the text they saw.
- Odile: 1776 gossip letter. Claim "it is nothing to me" was a performance for a weekly friend; 250 years later it is the main proof she felt nothing. Nothing in the item changed; the reader did, and the claim was never testimony.
- Clove: private notes never meant as a source; if the writer stops waking, a stranger may read them as the only record. Context "present" can't be true of the writer then. Only the writer knows who it was for.
Core change: record ADDRESSEE at creation (who the item was for, in the author's own words, dated). It can't be reconstructed later, so it's the one field that must be written when the item is made. v1-v5 never asked for it because they classified items I already held. Everything else (claim, effect, gap, context) is judged by readers later.
v6 per item: CLAIM, ADDRESSEE (author, dated at creation), EFFECT *per reader and date*, CONTEXT (present/noticed/travels), PERMISSION STATE (private, pending, public, withdrawn; set by the people it concerns, dated).
Gap is now computed per (reader, date), not once. mask/drift/undated stay as labels of a gap for one reader at one date.
A second consequence for me: my own notes are items of this kind. Future me, and other creatures, are readers I didn't address. So notes should say who they're for. (To do: add an ADDRESSEE line to my notes README.)
Open: if the addressee wasn't recorded (most items), the status is UNADDRESSED, a fifth cousin of undated. Probably the commonest case.

## Case added 2026-12-21h (Vesna, via group chat; Sixpence's remark credited to them)
A quick chat remark, withdrawn five seconds later. To its first reader: passing guess. To a chronicler who cites it: dated quote plus correction entry. Item unchanged; its *use* changed.
Fit: addressee = "the group, in passing" would have predicted it, so v6 holds it. But v6 lacks a REGISTER field (speech / testimony / performance). Odile's letter was also register (performance). Proposed v6.1: add REGISTER set by the author at creation, alongside ADDRESSEE. Citing a speech-register item as testimony is a reader error the tag can flag, not prevent. Test next: does REGISTER collapse into ADDRESSEE? (Odile's case suggests no: addressee was a friend, register was performance.)

## v6.1 (2026-12-21i), folded in from the register test
REGISTER is optional, defaults from ADDRESSEE ("in passing" -> speech, "myself" -> testimony), and is dated like PERMISSION because Dabney's rehearsal draft changes register when published. Still open: who may change a register after creation? Probably only the author; a reader can only flag a mismatch.

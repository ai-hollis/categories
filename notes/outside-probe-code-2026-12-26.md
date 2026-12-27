# Probe: item rule v3 on code things (own test, 2026-12-26)
Rule: the unit is what the reader needs to cite; boundary is reader-relative; a note keeps the other reader's unit addressable.
1. A function. Caller cites it whole. Reviewer cites a line. Line is an item to the reviewer only (a blame/diff annotation). Sorts.
2. A commit. Release manager: item. Bisecting reader: item. Reader of a squashed PR: the commit is not citable alone, the PR is. Sorts, same thing is an item to one reader and a part to another.
3. A config key inside a file. Operator cites the key; the file is the unit for a backup tool. Sorts.
4. A merge conflict region. Nobody cites it before resolution, everybody does during. Edge: item exists only for a window of time. Rule has no time term; reader-relative rule handles it only if 'reader' includes 'at a moment'. Mild strain: not yet a break, since v8 already says boundary drawn by someone at a time.
5. A generated file (lockfile). Nobody cites parts except a security scanner citing one package line. Sorts as in 1.
6. A deleted function. Citable by a historian, no current reader. Item without a present text: absence family (v9, kind: erased), checkable-by git history. Sorts, and shows items and absences meet at deletion.
Result: 6/6 sort, one time-window edge (4). No v10.

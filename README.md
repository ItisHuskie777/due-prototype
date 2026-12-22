# Due

An interactive prototype made for a university Human-Computer Interaction coursework. It is a web page laid out like a virtual learning environment, with one new entry: a list of deadlines across courses that says what it cannot see.

## Links

- **Interactive prototype:** https://itishuskie777.github.io/due-prototype/

## How to use the prototype

Every row in the list carries four small marks, one for each question a deadline raises: **What** is due, **When** (on whose clock), **Where** to hand it in, and whether that is **All of it**. A filled mark means the page can answer the question. A hollow mark is a button: click it to answer.

The prototype has no live data, so the Scenario menu beside the date is a demo control. Each entry sets the day and the place for one task, with the earlier tasks already done. It is not part of the design: in use the page would show today. The links open the same scenarios directly.

| Task | Scenario | Link | What to try |
|---|---|---|---|
| T1 | Sun 10 Jan, Edinburgh | [?day=sun](https://itishuskie777.github.io/due-prototype/?day=sun) | Read the list, the marks and the ring. Click a row to open the hand-in card. |
| T2 | Tue 12 Jan, Edinburgh | [?day=tue](https://itishuskie777.github.io/due-prototype/?day=tue) | Click the strip at the top and answer "Any coursework outside Learn?" for a course. Use "+ Add" to bring in a quiz from another site. |
| T3 | Thu 14 Jan, New York | [?day=thu](https://itishuskie777.github.io/due-prototype/?day=thu) | Click "Coursework 1 report". The card shows the deadline as the course wrote it, then on two labelled clocks. Open the hand-in site, submit, and come back. |
| T4 | Fri 15 Jan, Edinburgh | [?day=fri](https://itishuskie777.github.io/due-prototype/?day=fri) | Tick a row, then Undo. |
| Extra | Mon 29 Mar, New York | [?day=mar](https://itishuskie777.github.io/due-prototype/?day=mar) | Open the weekly quiz after the UK clock change. |
| Extra | Fri 11 Dec, a real coursework header | [?day=dec](https://itishuskie777.github.io/due-prototype/?day=dec) | Open "Coursework 2: Design Pictorial". Two sources disagree on where to hand in, and the header gives no time zone. |

The "Times" menu follows the time zone of your computer and lets you try another place. On the mock hand-in site, the switch "Alternative: checks on this page" shows a second design for the same step.

## Notes

- All course names, dates and sites are invented.
- It is not connected to Learn, Gradescope or any real system, and it stores nothing.
- Finding a date in selected text is simulated.

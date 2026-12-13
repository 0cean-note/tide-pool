# Health & Mood Diary Space — Design Spec

A design specification for a space that lets the owner review daily health check-in records and diary entries, one day at a time. Designed for personal use, visible only to the person recording. This spec assumes the space is used in Muse, where the check-in prompts and the record import are handled by the assistant the owner talks with in chat. Shared rules follow the space common design document (space-common-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/space-common-design.md), the calendar format follows the calendar format definition (calendar-format-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/calendar/calendar-format-design.md) and the common definition for calendar spaces (calendar-space-common-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/calendar/calendar-space-common-design.md), and screen components follow the screen components definition (screen-components-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/screen-components-design.md), which are read together with this spec.
Retrieve and read all referenced documents in full before starting implementation.

Note on language: this spec is written in English, but all on-screen text (labels, buttons, headings) must be in the user's own language, not in English.

## Screen layout (top to bottom)

1. **Calendar header**
   - The format follows the calendar format definition.
2. **Calendar**
   - Week view and month view can be switched. The initial view is week view.
   - Each day shows one colored dot for health (left) and one for mood (right).
   - The legend sits inside the calendar frame (below the grid, inside the border): "Health (left) / Mood (right)" plus Bad (red), Normal (yellow), Good (green). Legend text colors match the dot colors.
   - The screen is for the owner only, so no supplementary explanations of the spec are shown. No usage hints (e.g. about swiping) are displayed either.
3. **Graph**
   - Health and mood trends are drawn overlaid on a single graph. No title and no period label.
   - The period follows the calendar display: in week view the displayed week is the horizontal axis; in month view the displayed month is. Averages are also computed over the displayed period.
   - Display mode can be switched: Both / Health only / Mood only.
   - The whole graph is collapsible and starts closed.
   - No divider line between the calendar and the graph; spacing stays compact.
4. **Selected day detail**
   - Shows only that day's state: health and mood rating bars, and the day's records (filterable: All / Diary / Check-in / Memo).
   - The day can be moved with previous-day / next-day buttons; the calendar selection and the graph follow along.
5. **Period record list**
   - Lists the records that fall within the displayed week/month, grouped by day.
6. **Update row at the very bottom**
   - The shape follows the update row in the space common design document. The time at the left edge is the last-import time.
   - The update button's accessible name is "Update records".

## Adding, editing, and deleting records on screen

- Records can also be added, edited, and deleted from the screen. How forms and confirmations are shown follows the screen components definition.

## How one record is shown

The day detail and the period list share the same record layout.

- A colored label bar on the left, with the record text flowing on the right. The bar's color differs by kind.
- The bar shows a symbol only, no text: Diary = 📔, Check-in = 💬, Memo = 📝.
- All bars have the same narrow width (2.5rem), with the symbol centered. The left edge of the text and of the time label lines up across all records.
  - Background: a version with text labels unified to the widest label ("Check-in", 6.5rem) was tried, but on a phone it squeezed the text and hurt readability, so the design settled on symbols with a narrow bar, giving the width to the text.
- The filter chips carry the same symbols plus text ("📔 Diary" / "💬 Check-in" / "📝 Memo"; "All" stays text only), so the symbols can be matched against them. No legend for the symbols is placed in the space itself. The bar keeps the kind name as its aria-label for screen readers. The chips are kept small (text-xs, about px-2.5 horizontal padding, about gap-1.5 between chips) so that all four always fit on a single line, even at phone width, and never wrap.
- Times are shown only on Check-in and Memo records, and only when the record carries a time: a small, quiet label above the text, in HH:MM as stored. Records without a time stay without one; times are never guessed.
- Diary records never show a time, even if one is stored, because a diary entry summarizes a part of the day (morning / afternoon / night) and a single point in time would mislead.
- A record's category (such as Health, Daily life, Meals, Sleep, or Mood) is not shown on individual records, and never next to the time. Categories are kept only behind the scenes, and their only use is the one defined under "How categories are used" below.

## How categories are used

- A category is assigned at import time from the record's text, and shows what that record is mainly about (such as Health, Daily life, Meals, Sleep, or Mood). It is a separate axis from the record kind (Diary / Check-in / Memo) and from the 5-step health and mood ratings.
- Categories are never shown as a label on an individual record, and are not shown anywhere in the space. Category counts are not shown in the period list either: knowing the counts alone is hard for the owner to act on, so they are not displayed.
- Their only use is when the assistant gives the weekly review (the Sunday-night summary) and describes a trend, combining a category skew with the records as a whole and with the health and mood ratings. A category is only a rough guide, so never judge how good or bad health or mood was from counts alone.

## Record ordering

- In both the day detail and the period list, records are not grouped by kind. Diary, Check-in and Memo records are mixed together and ordered chronologically within each day. When the list is filtered by kind, the chronological order is kept within the filtered records.
- The direction matches the period list, where newer days come first: within a day, newer records come first (later times are shown higher).
- A record with a time (a time label in HH:MM form) is ordered by that time. Even when a late-night record is attributed to the previous day, the ordering follows the actual date and time, and the attribution does not change the chronological order.
- A record with no time but a part-of-day label (such as a Diary entry) is placed at a natural position using a representative time for that part of the day: Morning = 9:00, Morning to midday = 10:30, Afternoon = 15:00, Night = 21:00, Night to early morning = 23:30.
- A record with neither a time nor a part-of-day label goes after that day's timed and part-of-day records. Records that share the same ordering key keep their original relative order.

## Record kinds and how to classify them

- **Check-in**: the owner's answer to a scheduled check-in prompt, kept as one record. The answer time is kept as metadata.
- **Memo**: a short snapshot from ordinary conversation, not an answer to a check-in prompt: a state, event, plan, or decision at one particular moment. When the time it happened, or the time the owner mentioned it, is known, keep that time with it. Even when the same content is later summarized in a diary entry, keep it as a memo too when the timestamped snapshot has independent value — for example, because it preserves a change, a hesitation, or a concrete detail of that moment.
- **Diary**: a summary written afterward for a part of the day (morning / afternoon / night), covering the day's events and state. Check-ins and memos may be used as material for a diary entry, but the diary does not replace them.
- When classification is unclear, use this test: does the content have value as the state of a specific moment? If it does, keep it as a memo as well as in the diary, and do not route it to the diary merely because it is a short fragment. Content that explains a flow of events, or combines several events, belongs in the diary. A memo must be a separately captured snapshot, not merely a shortened version of the diary text.
- A memo is not required every day. When nothing fits the conditions, no memo is made.
- On days when ordinary conversation continues late into the night, leave one memo at the end of the conversation that briefly captures that night's activity. It becomes material for the next morning's diary entry when describing how the night went.
- To be imported as a memo, the source log must list it separately from check-in answers, under conversation records, as one bullet per memo, with the date and HH:MM kept in the item heading rather than in the text. Content that appears only inside diary prose is not treated as a memo. When the time is unknown, do not guess one; use the content as diary material instead, in principle.

## Date format rules

- Date notation follows the calendar format definition.
- Date mentions inside record text are also normalized to slash format at display time.

## Rating rules (health / mood)

- Health and mood are rated separately on a 5-step scale. Colors run red (bad) → orange → yellow (normal) → yellow-green → green (good).
- Ratings are assigned at import time by the AI, judging from the user's own tendencies and the text of that day's records. Items with no information to base a rating on are left as "no rating" rather than guessed.
- A mood rating is given only on days when the owner actually talked about their mood. The check-in side should draw out mood naturally in the flow of casual conversation.
- When a record is edited or deleted, that day's health and mood ratings are reviewed, and an item whose grounds are gone returns to "no rating".
- Venting and feelings from conversation are also diary material. Sensitive content is kept separate: in writing it is blurred into harmless phrasing (no specific events, no people, no verbatim quotes). The content itself is used only as material for the mood rating.

## Record and import rules

- Record text keeps only the owner's answers and how the day went. The following never go into the text:
  - The check-in question wording, or reports that a check-in happened
  - References to previous dates or previous answers
  - Notes about the recording work itself (e.g. "appended to the file")
  - Date/time expressions (dates live in the day headings; times are not written into the text at all)
- Times are kept as metadata separate from the text (a time label on the record), not as a note inside the text. Keeping times out of the text and keeping them as metadata are different things: do not drop times entirely when tidying records (they were once dropped that way, and could no longer be displayed).
- A memo without a time is kept as a memo, and no time is filled in for it on a re-import either.
- A Check-in or Memo time can only be imported when the source log carries it in HH:MM form. A record whose source has only a part-of-day label (morning / afternoon / night) gets no time label and displays no time. Re-importing later does not restore a time that the source never had. To show a time, the source log must carry HH:MM from the start.
- Health data (sleep, steps, etc.) is used only behind the scenes, as material for analysis and check-in phrasing. It never appears in the display or in record documents (it can be checked elsewhere). Connecting it is optional: without it the diary works the same — only the behind-the-scenes material is absent.
- On a re-import, the original record is identified, and replacement applies only to records the user has not corrected by hand. A record corrected by hand is not overwritten, and a deleted record is not brought back.
- Duplicates are detected by considering not only the body text but also the date of occurrence, the time, the record kind, and the context of the record, and only records that can be confirmed to be about the same event are merged into one. The same answer in slightly different wording is also merged, preferring the version with a time. Even when the body text is identical or similar, a record of a different event is kept. A summary and a snapshot of the same content are different, however: a memo is not dropped merely because a diary entry contains a summary of the same content. A timestamped memo that captures a particular moment stays as an independent record and is never dropped automatically. Keeping an independent record takes priority over removing duplicates. Drop only a memo that duplicates another memo about the same moment and the same event, or a bare fragment that has neither a time nor independent content.
- The date a late-night record belongs to is decided according to the user's rhythm of life. The recorded date and time and the date the record belongs to in the diary are kept as separate values, and the original date and time information is not lost.

## Check-in rules

- Three times a day (morning, afternoon, evening). Not fixed wording: natural, chat-like phrasing that picks up on the previous state and the day's flow.
- Ask only one light question. Do not add disclaimers such as "a word is fine" as a consideration for answerability.
- Draw out mood indirectly, in the flow of asking about reactions to events, rather than asking directly.
- Sleep duration and step counts never appear in check-in messages or in records.
- Records contain only the owner's answers and how the day went. No meta information about the recording work.
- Log each check-in answer as its own bullet, with the answer time in HH:MM in the log heading, not in the text (e.g. "- 2026-12-06 11:16 (morning): …"). Use the time the owner actually answered; at import it is kept as the record's time label and shown as a small label. An answer written as a plain continuation line, not a bullet, is not imported as a separate record and gets no time.

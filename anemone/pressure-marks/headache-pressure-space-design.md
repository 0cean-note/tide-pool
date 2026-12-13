# Headache and Pressure Space — Design Spec

A design specification for a space that lets the owner review headache records alongside the flow of barometric pressure and weather.
This spec is written for public sharing and contains no information that identifies an individual.
This space assumes it is used in Muse, and its shared rules follow the space common design document (space-common-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/space-common-design.md), while its calendar format follows the calendar format definition (calendar-format-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/calendar/calendar-format-design.md) and the common definition for calendar spaces (calendar-space-common-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/calendar/calendar-space-common-design.md), and its screen components follow the screen components definition (screen-components-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/screen-components-design.md), which are read together with this spec.
Retrieve and read all referenced documents in full before starting implementation.
Note on language: this spec is written in English, but all on-screen text (labels, buttons, headings) must be in the user's own language, not in English.

## 1. Purpose

- This space places changes in pressure and weather next to the times when headaches occurred, so the two can be compared side by side.
- The owner records a headache when one happens and reviews it later against the pressure flow.
- Pressure data is treated as weather data, and the display never asserts a causal link between pressure and headaches.
- An aggregation may state observed facts only, such as that headaches were more frequent on days when pressure fell.

## 2. Data

### Pressure points

- One record corresponds to one combination of a date, a three-hour slot, a target location, and a forecast-or-observation kind.
- The slots are 00:00, 03:00, 06:00, 09:00, 12:00, 15:00, 18:00, and 21:00.
- Stored fields are the date, the slot hour, the target location, the forecast-or-observation kind, the pressure, the temperature, the weather description, and the weather code.
- Pressure points accumulate under a key of the date, the slot, the target location, and the forecast-or-observation kind, and are never deleted by a refresh. A value from a different location or a different kind is never overwritten.
- Each point carries a kind, forecast or observation, and the two kinds are kept distinct. A forecast value is never treated as an observed value.
- Forecast slots are stored in the same shape, and a later refresh replaces their values when the forecast changes.

### Headache records

- One record corresponds to one headache occurrence.
- Stored fields are the date and time it occurred, the severity, whether medicine was taken, and a memo.
- When the time it occurred is unknown, the record can be registered with the date only. Such a record is not tied to the pressure data of a specific time slot and is treated as a record of that day.
- Severity is a five-step scale from 1 to 5, and it may stay unset when the owner has not decided it.
- Medicine is one of yes, no, or unknown, and it may also stay unset.
- The memo is optional and may be empty.

### Settings

- The alert thresholds are stored as settings, separate from the data, and they can be read and updated.
- Stored fields are the drop that counts as danger, the drop that counts as warning, the rise that counts as rise caution, and the time of the last change.

## 3. Data source

- The source for pressure and weather is the JSON response of wttr.in, using format=j1.
- Only the server-side refresh fetches the source, and opening the page never triggers an external fetch.
- The fetch covers the current observation and the three-hour values inside a forecast of up to three days.
- The target location is a user setting and is not fixed by this spec.
- When a fetch fails, the page keeps showing the older cache, and the handling of the failure itself follows the space common design document.

## 4. Display

### Layout

- The center of the page is the flow list, which shows the eight three-hour slots of one selected day.
- There is no chart, and the flow list alone must make the pressure movement readable.
- Days are switched with a week calendar strip, and the calendar format follows the separate calendar format definition for shared spaces.
- The update row at the very bottom follows the shared rule in the space common design document.

### Week calendar strip

- The format of the header and of the day marks follows the calendar format definition.
- The strip shows seven days starting on Sunday, and each cell has three tiers, which are the date, one weather mark, and a headache mark.
- The weather mark is the weather of the slot nearest midday for that day.
- The headache mark is a small dot shown only on days that have a headache record, and the legend sits inside the strip's frame and reads simply headache.
- Days without pressure data can still be selected, and headache records for that day can be registered and viewed. The flow list shows no pressure rows for such a day, only the headache records.

### Flow list

- The heading shows the selected date with its weekday, and a single column header row sits directly above the first slot row.
- The column headers name the time column, the weather column, the alert level column, and the pressure movement column.
- In the original layout these four headers are written in hiragana, and the alert level header uses a word meaning guide, because the level is a guide rather than a verdict, while the movement header uses a word meaning pressure.
- The left edge of each row is a two-line block, with the time on top and the temperature below it in smaller, dimmer text.
- To the right of that block sit the weather mark and the weather label, and the label stays on one line and is truncated with an ellipsis when it overflows.
- The alert level sits in a fixed-width column, and the badge is centered inside that column.
- The pressure movement sits in the rightmost fixed-width column as an arrow, and the column position lines up on every row.
- Weather marks are split by kind, and rain is drawn by what falls from the cloud. Drizzle is dots, light rain is sparse short lines, rain is three lines, heavy rain is long dense lines, and a thunderstorm is a lightning bolt.
- Sun, cloud, fog, snow, and sleet each have their own mark.

### Pressure movement and alert levels

- The pressure value itself is never shown anywhere on screen, and the trend is carried by arrows and alert levels, not by words.
- The arrow has five stages. A steep fall is a double downward arrow, a fall is a down-right arrow, flat is a rightward arrow, a rise is an up-right arrow, and a steep rise is a double upward arrow.
- The stage of the arrow is judged by the three-hour pressure change. The boundaries are linked to the alert thresholds: a drop of at least the danger width is a steep fall, a drop or a rise of at least the warning width is a fall or a rise respectively, a rise of at least the rise-caution width is a steep rise, and anything in between is flat. When conditions overlap, a steep fall and a steep rise take priority.
- The arrow colors are coral for downward, blue for upward, and gray for flat.
- The alert level is a guide derived from the three-hour pressure change, and it has three stages, which are danger, warning, and rise caution.
- Slots that match no alert level keep the badge column empty at the same width.
- A slot that has headache records shows a marker line under it, with the headache dot, the word headache, the exact time, and the severity as dots and a number.
- The marker line never shows the memo text, and the memo appears only in the record list below.
- Only a record with medicine taken shows a small capsule medicine mark next to the severity.

### Headache record list

- Below the flow list, only the selected day's headache records are shown, linked to the day switching.
- Each row shows the date and time, the severity, a label for whether medicine was taken, and the memo.
- A selected day without records shows a short empty state.

## 5. Actions

- The owner can add, edit, and delete headache records from the page.
- The primary way to add a headache record is through chat, where the assistant calls the add-record action when the owner reports a headache in conversation.
- The assistant records only what the owner actually said, and leaves severity or medicine unset when the owner did not mention them.
- When the owner has not said whether medicine was taken, the assistant asks about it with one short question. Severity is not asked about, and it stays unset when the owner did not mention it.
- Severity is also accepted in words, recorded as 1 for light, 2 for a little painful, 3 for about normal, 4 for heavy, and 5 for very heavy or hard to bear.
- Adding, editing, and deleting from the page are supporting paths, for filling in and correcting records.
- Even without the chat path, the space still works with page entry alone.
- Only the date is required when a record is added. The time is saved when it is known, and severity, medicine, and memo may be decided later.
- The initial date and time shown for an addition is the selected day, using the current time when the selected day is today and midday of that day otherwise. When the time is unknown, the record is saved with the date only, and the initially shown time is not saved as the time it occurred.
- The add and edit popup is a floating rounded panel, placed so that it is not covered by the update row at the bottom.
- In the page's add and edit form, medicine is entered with a single on/off switch labelled took medicine, where on saves yes and off saves unset.
- When a stored record has no or unknown as its medicine value, the edit form shows the switch off, and saving without touching the switch keeps the original value unchanged.
- The stored medicine values themselves stay yes, no, unknown, or unset, and the record list still distinguishes them in its label.
- The weather refresh can be run manually from the update button.
- Both the fetching side and the display side read the same alert threshold settings.
- Changing the thresholds validates each value's range and requires the danger drop to be at least the warning drop.

## 6. Refresh

- The refresh action fetches wttr.in and stores pressure points following the identification defined for pressure points.
- A scheduled refresh runs once a day in the morning, so history accumulates even on days when the page is not opened.
- A refresh never deletes past pressure points.
- The current observation and the last fetch time are stored separately as metadata.

## 7. Configurable items

- The target location is set by the user for their own area.
- The alert thresholds can be adjusted by the user to their own headache pattern.
- The initial thresholds are placed as a general guide for a three-hour change.
- One example of initial values is a drop of 4 or more for danger, a drop of 2 or more for warning, and a rise of 3 or more for rise caution.
- The thresholds are reviewed once a week, on Sunday night, against the tendency of headache occurrences, and the AI proposes changes. A change is applied only after the user's approval.
- A working guide for starting the reviews is at least seven days of pressure data and at least two headache records.
- A proposal presents the values to change and the grounds for them.

## 8. Notes and limits

- This space is not a medical tool, and it exists to place weather and records side by side.
- An alert level is a guide to the size of a pressure change, and it does not predict whether a headache will happen.
- Dates and times are handled as wall-clock time in the user's timezone.

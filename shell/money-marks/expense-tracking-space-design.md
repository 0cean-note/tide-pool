# Expense Tracking Space — Design Spec

A design specification for a space that aggregates expenses by period and lets the owner review them through category breakdowns and a comparison with the previous period.
This space assumes it is used in Muse. Its shared rules follow the space common design document (space-common-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/space-common-design.md), and the shapes of its screen components follow the screen components definition (screen-components-design.md, https://github.com/0cean-note/0cean-note/blob/main/ebb-and-flow/screen-components-design.md), which are read together with this spec.
Retrieve and read all referenced documents in full before starting implementation.

## 1. Purpose

- Record daily expenses so the total and breakdown of each period (an aggregation cycle) can be reviewed.
- Provide material for looking back at how spending changed, through the difference from the previous period.
- Savings progress and account balances are not handled. The space is limited to recording and aggregating expenses.

## 2. Data

- One expense record consists of a date, an amount, a category, a memo, a source, and a flag for whether it is included in the aggregation. A record that is not included is identified by that flag.
- Amounts are never converted automatically. Only amounts settled in the currency the user has set are aggregated.
- A category is a classification the user decides in settings (such as Food, Eating out, Shopping, Beauty, Hobbies, Medical). One category is attached to each record.
- The memo is optional and holds a short note, such as what was bought or the store name.
- The source shows where the record came from (a report in chat, a card statement notification email, or manual entry).
- Aggregation is done per period. The start day of a period is decided by the user in settings. In a month where the specified start day does not exist, the last day of that month is the start day.

## 3. Data sources

- The user selects the sources in settings, and several can be combined.
  - Report in chat: the assistant records expenses the user reports in chat, at the time they are reported.
  - Automatic aggregation of card statement notification emails: the assistant periodically aggregates card usage notifications that arrive in the email service the user selected, and records them. Which card and which notification format applies depends on the user's environment, so the target is specified in settings.
  - Manual entry: the user records directly from the add form on screen.
- When the same expense arrives from more than one source, it is merged into one record, judged by date, amount, and content, together with the identifying information of the source. Separate payments are not merged, even when the date, the amount, and the store are the same.
- A refund or a cancelled payment is applied only when the corresponding original expense can be uniquely identified, and only once. When it cannot be identified, the original expense is left unchanged.
- For items whose store name or content cannot be read from a notification email, record only what could be read; missing information is not invented.
- When retrieval fails, the failure is treated as a failure and retried at the next update; it is not judged as "there was no expense".

## 4. Display

- The center of the screen is the aggregation of the selected period.
- The aggregation unit (such as one month or one year) is switched with tabs that ride on top of (outside) a frame, with the selected tab appearing merged into the frame (following "Tabs and frames" in the screen components definition).
- The total is shown large, with the record count placed small beside it. Below it, the period range and buttons for moving to the previous and next period are placed.
- Category totals are listed in descending order of amount. Each row shows the category name and count, the amount and its percentage of the whole, and a bar whose length follows the amount. Bar colors are unified to the accent color (following "Color scheme" in the screen components definition).
- The comparison with the previous period is shown under the total, in a short form such as "Previous period ±¥○○", only when data for the previous period exists.
- The record list sits below the aggregation and can be filtered by category. The selected period's records are grouped into day cards, newer days first, and each card shows that day's total and count. Each record carries a category chip, the amount, the memo, and edit and delete buttons.
- A bar is fixed at the bottom of the screen, holding an add button. This space does not place the shared update row (a difference from the space common design document).

## 5. Actions

- The aggregation unit is switched by tabs, and the period by previous/next buttons or by swiping left or right.
- Records are added from a popup opened by the add button in the bottom bar. Editing uses the same popup, opened from each record's edit button (following "Popups" in the screen components definition).
- Confirmation popups follow the confirmation pattern in the screen components definition.

## 6. Updates

- For sources that use automatic aggregation, the update interval is decided by the user in settings.
- Import is replace-based: retrieving the same record again does not count it twice.
- An updating state is shown until the update finishes, and the last updated time is then replaced with the new one.
- When a fetch fails, the existing data and the last successful update time are kept, and the last updated time advances only when an update completes normally.

## 7. Per-user settings

- Source selection (the combination of report in chat, automatic aggregation of card statement notification emails, and manual entry)
- The target of automatic aggregation (email service, card, notification type)
- The interval of automatic aggregation
- The start day of the period
- The set of categories (names and order)
- The accent color
- Funds to exclude from aggregation (for example, cash managed separately can be excluded)

### Settings example (the current environment)

- Sources are the combination of report in chat and automatic aggregation of card statement notification emails.
- The period starts on the 16th (a cycle matched to the card's closing day).
- Categories are Medical, Beauty, Fixed costs, Transport, Shopping, Eating out, Food, Hobbies, Clothing, and Other.
- The accent color is pink (#e40883).
- Cash managed separately is set to be excluded from aggregation.

## 8. Notes

- Card statement notifications can arrive later than the actual use. The aggregation reflects the information as of when it arrived, and late arrivals enter at the next update.

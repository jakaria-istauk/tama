# Roadmap

Tama already covers the core of a hosted kanban tool: boards with kanban, grid,
list and calendar views, cards with tasks, labels, custom fields, due dates and
attachments, card templates and recurring cards, saved board filters, real-time
updates, Trello import, webhooks, notifications and an MCP server for AI
assistants.

This page lists the features people most often miss when they move from Trello,
Asana or similar tools, and how each one fits into the code. Order is by value
to users against effort. Each feature ships as its own pull request, with the
server and client changes in separate commits.

Progress:

- [x] 1. Saved filters ([#7](https://github.com/jakaria-istauk/tama/pull/7))
- [x] 2. Calendar view ([#11](https://github.com/jakaria-istauk/tama/pull/11))
- [x] 3. Card templates ([#15](https://github.com/jakaria-istauk/tama/pull/15))
- [x] 4. Recurring cards ([#16](https://github.com/jakaria-istauk/tama/pull/16))
- [x] 5. Automation rules ([#17](https://github.com/jakaria-istauk/tama/pull/17))
- [x] 6. Start dates and timeline view ([#19](https://github.com/jakaria-istauk/tama/pull/19))
- [ ] 7. Card dependencies
- [ ] 8. Board templates
- [ ] 9. Email to board
- [ ] 10. Time reports

Dashboard refresh (see [Dashboard refresh](#dashboard-refresh)):

- [ ] 11. Floating panels and view bar
- [ ] 12. Filter side panel
- [ ] 13. Card quick actions
- [ ] 14. Mark cards complete from the board
- [ ] 15. Board switcher
- [ ] 16. Card modal layout
- [ ] 17. Self-explaining menus and empty states
- [ ] 18. Routable panels
- [ ] 19. List actions: copy, move all, collapse
- [ ] 20. Board backgrounds and header tint
- [ ] 21. Share link and join requests
- [ ] 22. Board visibility
- [ ] 23. Personal inbox
- [ ] 24. Planner
- [ ] 25. Member activity and notification filters
- [ ] 26. Board export and print

| # | Feature | Status | Size |
| --- | --- | --- | --- |
| 1 | Saved filters | ✅ Done ([#7](https://github.com/jakaria-istauk/tama/pull/7)) | M |
| 2 | Calendar view | ✅ Done ([#11](https://github.com/jakaria-istauk/tama/pull/11)) | M |
| 3 | Card templates | ✅ Done ([#15](https://github.com/jakaria-istauk/tama/pull/15)) | M |
| 4 | Recurring cards | ✅ Done ([#16](https://github.com/jakaria-istauk/tama/pull/16)) | M |
| 5 | Automation rules | ✅ Done ([#17](https://github.com/jakaria-istauk/tama/pull/17)) | L |
| 6 | Start dates and timeline view | ✅ Done ([#19](https://github.com/jakaria-istauk/tama/pull/19)) | L |
| 7 | Card dependencies | ⏭️ Next | M |
| 8 | Board templates | 💤 Later | S |
| 9 | Email to board | 💤 Later | L |
| 10 | Time reports | 💤 Later | S |
| 11 | Floating panels and view bar | ⏭️ Next | M |
| 12 | Filter side panel | ⏭️ Next | M |
| 13 | Card quick actions | 📋 Planned | M |
| 14 | Mark cards complete from the board | 📋 Planned | S |
| 15 | Board switcher | 📋 Planned | M |
| 16 | Card modal layout | 📋 Planned | M |
| 17 | Self-explaining menus and empty states | 📋 Planned | S |
| 18 | Routable panels | 📋 Planned | S |
| 19 | List actions: copy, move all, collapse | 📋 Planned | M |
| 20 | Board backgrounds and header tint | 📋 Planned | M |
| 21 | Share link and join requests | 📋 Planned | L |
| 22 | Board visibility | 💤 Later | L |
| 23 | Personal inbox | 💤 Later | L |
| 24 | Planner | 💤 Later | M |
| 25 | Member activity and notification filters | 💤 Later | S |
| 26 | Board export and print | 💤 Later | M |

Each feature must also be exposed through the MCP server (`server/api/controllers/mcp/`)
so AI assistants can use it, and through the REST API and Swagger docs.

## 2. Calendar view ✅ Done

Shipped in [#11](https://github.com/jakaria-istauk/tama/pull/11). A week view
and drag and drop on touch devices are left for later.

Cards with a due date on a month or week calendar; drag a card to another day to
change its due date.

- **Server:** add `calendar` to `Board.Views` (`server/api/models/Board.js`). The
  `default_view` column is plain text, so no migration is needed. Cards already
  carry `dueDate` and `isDueCompleted`.
- **Client:** add `CALENDAR` to `BoardViews` (`client/src/constants/Enums.js`),
  an icon in `client/src/constants/Icons.js`, the view switch in
  `BoardActions/RightSide`, and a `CalendarView.jsx` next to `GridView.jsx` and
  `ListView.jsx` in `client/src/components/boards/Board/`. Dropping a card
  dispatches the existing card update action with the new `dueDate`.
- **Filters:** the view reuses the board's current filters, so filtered cards
  stay hidden.
- **Library:** build the month grid by hand with `date-fns` (already a
  dependency) rather than adding a calendar library.
- **Tests:** a reducer and selector test for cards grouped by day, and a browser
  check of drag to reschedule.

## 3. Card templates ✅ Done

Shipped in [#15](https://github.com/jakaria-istauk/tama/pull/15). Templates are
hidden by the client's list card query rather than left out of board responses,
so the client can list them and open them in the card modal.

Save a card as a template and create new cards from it, with labels, task lists,
custom fields and description filled in.

- **Server:** add an `is_template` boolean to `card` (migration, default
  `false`). Templates live in the board's lists but are hidden from normal views
  and from MCP list results unless asked for. Creating from a template reuses
  `helpers/cards/duplicate-one.js`, then clears `is_template`.
- **Client:** "Save as template" in the card actions menu; a "From template"
  choice in the add-card form of each list; a templates section in board
  settings to rename or delete them.
- **Tests:** controller tests for create-from-template copying labels, tasks and
  custom field values, and that templates do not appear in normal card lists.

## 4. Recurring cards ✅ Done

Shipped in [#16](https://github.com/jakaria-istauk/tama/pull/16). A recurrence
also stores its board and IANA time zone, and the hook claims due rows and moves
them to their next run before making cards, so a failed run is skipped rather
than retried every minute. Runs missed while the server was down make one card.
Shifting the template's due date with each run is left for later.

Create a card on a schedule (daily, weekly on chosen days, monthly on a day) in a
chosen list, from a template card.

- **Server:** a new `card_recurrence` table (`template_card_id`, `list_id`,
  `rule` as an RFC 5545 `RRULE` string, `next_run_at`, `creator_user_id`). A new
  Sails hook `recurrence` runs once a minute, takes due rows with
  `SELECT … FOR UPDATE SKIP LOCKED` so several server instances never create the
  same card twice, duplicates the template and sets the next `next_run_at`.
  Parse rules with the `rrule` package.
- **Depends on:** card templates (3).
- **Client:** a "Repeat" step in the template's card actions with a simple
  picker (every day, every week on …, every month on day …) that writes the rule.
- **Tests:** rule-to-next-run unit tests across month ends and time zones; a hook
  test that two concurrent runs create one card.

## 5. Automation rules ✅ Done

Shipped in [#17](https://github.com/jakaria-istauk/tama/pull/17). Changes made by
a rule can trigger other rules, but never the same rule again and only three
rules deep. A due date trigger only covers due dates that pass while the rule is
on. There is no separate "send a notification" action: a comment action that
@mentions people notifies them.

Per-board rules in the form "when this happens, do that", like Trello's Butler.

- **Triggers:** card created in a list, card moved to a list, label added, due
  date passed, all tasks completed.
- **Actions:** move card, add or remove label, add or remove member, set or clear
  due date, mark due date complete, post a comment, send a notification.
- **Server:** `board_automation` table (`board_id`, `trigger` JSON,
  `actions` JSON array, `is_enabled`, `creator_user_id`). Listen on the existing
  `event-bus` hook for card events. Run actions through the same card helpers
  that controllers use, as the rule's creator, so permissions and real-time
  updates work as usual. Mark automated changes in the action log and skip
  triggers caused by the same rule, to stop loops; cap actions per event.
- **Client:** an "Automation" pane in board settings with a list of rules and a
  form that builds trigger and actions from selects.
- **Tests:** a test for each trigger and action, and a loop test (a rule that
  moves cards into its own trigger list runs once).

## 6. Start dates and timeline view ✅ Done

Shipped in [#19](https://github.com/jakaria-istauk/tama/pull/19). Rows are per list
only; rows per member and moving cards between rows by dragging are left for later.
Cards without dates wait in a tray and get a due date when dropped on the timeline.

- **Server:** add `start_date` to `card` (migration, nullable), with validation
  that it is not after `dueDate`.
- **Client:** a start date field next to the due date in the card modal; a
  `timeline` board view with one row per list (or per member) and cards drawn
  from start to due date, dragged to move or resize.
- **Depends on:** the calendar view (2), which sets up the view plumbing.

## 7. Card dependencies

"Blocked by" links between cards, shown as a badge on blocked cards.

- **Server:** `card_dependency` table (`card_id`, `blocked_by_card_id`), within
  one project, with a cycle check on insert.
- **Client:** a "Blocked by" section in the card modal with a card search; a
  badge on the card in every view while any blocker is open.
- **Automation:** a trigger "all blockers done" once rules (5) exist.

## 8. Board templates

Create a new board from an existing one, with its lists, labels and custom
fields but no cards (or with template cards only). Extend
`controllers/boards/create.js` with a `sourceBoardId` input next to the existing
Trello `importType`.

## 9. Email to board

Each board gets a private address; an email to it becomes a card, with the body
as description and attachments as files. Needs an inbound mail service (SMTP
receiver or a provider webhook such as Mailgun or Postmark) and is optional per
install, so it is last.

## 10. Time reports

Cards already have a stopwatch. Add a per-board report of time per card, member
and label over a date range, with CSV export. Needs a `card_time_entry` table so
that time is kept per user and per session, not only as a running total.

## Dashboard refresh

A smooth, minimal board screen in the spirit of Trello's current design: content
in floating rounded panels, one control per job, every option explained in a
line, and no upsells. Items 11 to 20 are mostly client work and can run next to
the feature list above; 21 to 26 add functionality Tama lacks today.

Design rules for every item:

- **Panels, not pages.** Board, side panels and dialogs are rounded surfaces with
  a soft shadow over the board background, built from the existing colour-scheme
  tokens so all schemes and dark mode keep working.
- **Side panels for tools you use with the board in view** (filter, menu,
  visibility, activity); centred dialogs only for focused tasks (share, card,
  board switcher).
- **One line of help per option.** Menus show a title and a short description.
- **Every panel has a URL** where it makes sense, so back, reload and shared links
  work.
- **Keyboard first.** Every new panel opens from a shortcut listed in
  `KeyboardShortcutsModal`, closes with Escape and returns focus.
- **Light.** No new UI library; reuse `lib/custom-ui` and `date-fns`. Code-split
  each new panel with `React.lazy`.

### 11. Floating panels and view bar

- **Client:** a pill-shaped bar fixed at the bottom of the board
  (`components/boards/Board/`) that switches Kanban, Grid, List, Calendar and
  Timeline, and toggles the side columns from 23 and 24 once they exist. It
  replaces the view switch in `BoardActions/RightSide`. The board and the
  sidebar become floating panels with a gutter, with a drag handle to resize the
  sidebar, stored per user in local storage.
- **Tests:** a browser check of every view switch and of the layout at phone
  width, where the bar becomes a bottom tab bar.

### 12. Filter side panel

Replace the filter popups in `BoardActions/Filters.jsx`, `DueFilterStep.jsx` and
`SavedFiltersStep.jsx` with one panel sliding in from the right.

- **Sections:** keyword (cards, members, labels, custom field values); members
  with "No members" and "Cards assigned to me" first; card status (complete, not
  complete, using 14); due date ranges (no dates, overdue, next day, week, month)
  with coloured clock icons; labels as colour bars; lists; custom fields; saved
  filters at the top with save and delete.
- **Behaviour:** filters apply live, the board stays visible, a count badge on the
  filter button shows active filters, and "Clear all" resets them. No server
  change: it drives the existing filter state and saved filters (1).

### 13. Card quick actions

- **Client:** a pencil button on card hover opens the card in place: the title
  becomes editable with Save, other cards fade, and a column of actions sits next
  to it: Open card, Edit labels, Change members, Change cover, Edit dates, Move,
  Copy card, Copy link, Archive. It reuses the steps in
  `components/cards/CardActionsStep/` and `EditName.jsx`. Copy link is new and
  writes the `/cards/:id` URL to the clipboard.
- **Tests:** a browser check that Escape cancels without saving and Enter saves.

### 14. Mark cards complete from the board

A round checkbox before the card title, shown on hover and always on completed
cards, with completed titles dimmed.

- **Server:** allow `isClosed` in `controllers/cards/update.js` and the MCP card
  update tool. When the board has a list of the closed type, an option in board
  settings moves completed cards there.
- **Client:** the checkbox in `components/cards/Card/`, the same toggle in the card
  modal next to the title, and the "card status" section in the filter (12).
- **Automation:** a "card marked complete" trigger for rules (5).

### 15. Board switcher

A centred dialog with the board behind it blurred, opened from the view bar and
with a shortcut.

- **Client:** a search box, project filter chips, recent boards as thumbnails of
  their background, and collapsible project groups. Pinned boards come first.
  Recent and pinned boards live in user preferences, not local storage, so they
  follow the user between devices.
- **Server:** a `recentBoardIds` and `pinnedBoardIds` pair in user settings,
  updated when a board is opened.

### 16. Card modal layout

- **Client:** `components/cards/CardModal/` gets a header with the list name as a
  dropdown that moves the card, the complete checkbox (14) next to the title, a
  row of chips (Add, Labels, Dates, Checklist, Members) under it, and comments
  and activity in a right column with a "Show details" toggle. On narrow screens
  the comments column moves below.
- **Tests:** a browser check at desktop and phone width.

### 17. Self-explaining menus and empty states

- **Menus:** the board menu, list actions and Create menu show an icon, a title
  and a one-line description, grouped by sections with dividers like the Trello
  board menu. List actions gain shortcuts to automation ("When a card is added
  to this list…") that open the rule form prefilled.
- **Empty states:** a small illustration and one sentence for an empty board, no
  notifications, no automation rules (with three example rules) and an empty
  inbox (23). Illustrations are inline SVG using theme tokens.

### 18. Routable panels

Open panels change the URL: `/boards/:id/automation`, `/boards/:id/settings/:pane`,
`/boards/:id/activity`. Cards already use `/cards/:id`. Escape and the close
button go back in history instead of leaving the panel open. Add the paths to
`constants/Paths.js` and the router.

### 19. List actions: copy, move all, collapse

- **Server:** `controllers/lists/duplicate.js` copying the list with its cards
  (reusing `helpers/cards/duplicate-one.js`), and `controllers/lists/move-cards.js`
  moving every card to another list in one request. Both go into the REST API,
  Swagger and MCP.
- **Client:** Copy list, Move all cards and Collapse list in
  `components/lists/List/ActionsStep.jsx`. A collapsed list shows as a narrow
  column with its name and card count; collapsed state is per user.

### 20. Board backgrounds and header tint

Backgrounds are set per project today (`Project.backgroundType`,
`backgroundImageId`, `backgroundGradient`).

- **Server:** the same three fields on `board` (migration, nullable), falling back
  to the project background when empty.
- **Client:** "Change background" in the board menu with gradients, colours and
  uploaded images. The board header takes a translucent tint sampled from the
  background (average colour of a scaled-down image), so the title and buttons
  stay readable on any image.

### 21. Share link and join requests

The Share dialog today adds existing users only.

- **Server:** a `board_invite` table (`board_id`, `token`, `role`, `expires_at`,
  `creator_user_id`) and a `board_join_request` table. Opening an invite link
  while signed in adds the user at the link's role, or files a join request when
  the board requires approval. Owners can delete a link to revoke it.
- **Client:** a Share dialog with an "email or name" field and role select, a
  "Share with a link" row (create, copy, delete) and tabs for Board members and
  Join requests, with a role dropdown per member.
- **Security:** tokens are random 32-byte values, stored hashed, and rate-limited
  on use.

### 22. Board visibility

- **Server:** a `visibility` column on `board`: `private` (members only),
  `project` (all project members can view) or `public` (anyone with the URL can
  view read-only, never edit). Public boards are off unless an admin enables them
  in instance settings.
- **Client:** a visibility side panel with each option and a line explaining who
  can see the board, and a badge in the board header.

### 23. Personal inbox

A private list per user, shown as a left column on every board, for capturing
to-dos before they belong to a board.

- **Server:** a personal inbox board per user, created on first use and hidden
  from projects. Cards dragged from the inbox to a board move there with the
  existing card move.
- **Client:** the inbox column, toggled from the view bar (11), with a quick-add
  field. Email to board (9) can later deliver to the inbox too.

### 24. Planner

A column of days (Today, Tomorrow, …) listing the cards assigned to the user that
are due or start on each day, across all boards.

- **Server:** a `GET /api/users/me/planner?from&to` endpoint returning those cards.
- **Client:** the planner column with a month picker and Today button, toggled
  from the view bar. Dragging a card to a day sets its due date. Connecting
  external calendars is out of scope.

### 25. Member activity and notification filters

- **Client:** clicking a member avatar on the board opens a card with their name,
  "View board activity" (the activity pane filtered to them) and, for the user,
  "Edit profile". The notifications panel gets an "Only show unread" toggle and an
  empty state.

### 26. Board export and print

Export a board as JSON (lists, cards, labels, tasks, comments, custom fields) and
as CSV (one row per card), and a print stylesheet for the kanban view. The JSON
format should be importable by the board templates work (8).

## Not planned

- **Hosted Tama for third parties.** The PLANKA Community License does not
  allow running it as a commercial service for others.
- **Native mobile apps.** The web app works on phones; effort goes to the
  features above first.

# Deadline Buddy

A single-page assignment deadline tracker for college students (Project Better Tomorrow, Sem 3 C29).

## Problem
Assignment deadlines are announced across WhatsApp groups, teachers and online platforms, so students forget or miss them. Deadline Buddy keeps them in one dashboard.

## Run
No install needed. Open `index.html` in any modern browser.

## Features
- Add an assignment: name, subject, due date, priority (High / Medium / Low)
- Summary: total, pending, completed
- Days left, "Due today", "Due tomorrow" and "N days overdue" labels
- Complete / Undo and Delete
- Filter: All, Pending, Completed
- Sorted by completion, then due date, then priority
- Saved in the browser (`localStorage`), so data survives a refresh
- Light and dark mode, mobile friendly

## Structure (all inside `index.html`)
- Data: `load()` / `save()` with try/catch and shape checks on stored data
- Logic: `daysLeft()`, `leftText()`, sorting and filtering in `render()`
- UI: DOM built with `textContent` (no `innerHTML`), so typed text cannot inject HTML

## Manual test checklist
1. Submit with empty name: error shown, nothing added
2. Submit with no date: error shown, nothing added
3. Add an assignment due today: shows "Due today"
4. Add one due yesterday: shows "1 day overdue"
5. Add one due tomorrow and one in 10 days: ordered by date
6. Complete, Undo, Delete: stats update each time
7. Refresh the page: data is still there
8. Type `<b>test</b>` as a name: shown as plain text
9. Switch filters: list changes correctly

## Limitations / future work
- Data lives only in one browser on one device (cloud sync and login are future work)
- No notifications yet
- No automated tests yet; testing is manual (checklist above)
- Ideas: reminders, calendar import, recurring tasks, edit assignment

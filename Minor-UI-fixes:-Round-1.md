## Minor tweaks - COMPLETED DO NOT ADD TO THIS PAGE

Fixes below are completed in (ui‐nits‐1) branch, see: https://github.com/swbooksmugglers/swbs-issue-tracker/issues/22

Use [Minor UI fixes: Round 2](https://github.com/swbooksmugglers/swbs-issue-tracker/wiki/Minor-UI-fixes:-Round-2) for new ideas/bug fixes.

### General UI

- [x] standardized UI date formats
- [x] datatable row: action icon column should not wrap

### Server Side

- [x] Check if collection is auto-created for users on account activation -> A collection is created lazily, the first time an authenticated user hits one of the collection flows that needs it.

### Home Page

- [x] Home page display last 5 `Recent Additions` on the page
- [x] Home page needs to have intro blurb telling users how to use the site
- [x] My activity remove entity column

### Admin Page

- [x] Manage entity workflows: if search doesn’t find anything display the add dialog, no need to display the add button

### Collection Page

- [x] update the title copy in the edit collected item dialog to read "Edit My Book", also updated the tooltip text
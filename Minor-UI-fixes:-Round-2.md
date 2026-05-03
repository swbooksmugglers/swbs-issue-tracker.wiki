# Minor Tweaks

## Universal

- [ ] Update `Book type` to `Format`

## Admin Page

### User Management

- [ ] Move `Add User` button to the same row as the Filter input on the Users datatable, have the button aligned right
- [ ] Users Datatable Filter input should use client side filter (like Search Results Filter input)
- [ ] Delete User modal should have buttons arranged [Delete][Cancel]
- [ ] Delete icon needs "Delete user" tooltip

### Audit Log
- [ ] Audit Log Datatable Filter input should use client side filter (like Search Results Filter input)
- [ ] Audit Log detail modal the [Close] button should have an outline

### Archive Import

- [ ] Organize buttons by Alphabetical sort
- [ ] Book form modal use `sideprops` for each option
   - Used in ISBN Import & Manage Books

### Archive Management

- [ ] Organize buttons by Alphabetical sort
- [ ] Manage Authors, Manage Books, Manage Publishers, Manage Roles
   - Use static `sideprops`
- [ ] Manage Exclusives
   - Use static `sideprops` = Search by exclusive (Enter at least 3 characters)
- [ ] Manage Eras
   - Use static `sideprops` = Search by era (Enter at least 3 characters)
- [ ] Manage Series
   - Remove the sort order index
   - Use static `sideprops` = Search by series (Enter at least 3 characters)
- [ ] Manage Sub-series
   - Use static `sideprops` = Search by sub-series (Enter at least 3 characters)
   - Search success: results table should only show sub-seris, not series: sub-series
   - Search no results: Add sub-series workflow
       - Use static `sideprops` for Series
       - Update sub-series static `sideprop` from `Name` to `Sub-series`
- [ ] Manage Collection Customizations
   - Use static `sideprops` = Search by customizations (Enter at least 3 characters)
- [ ] Manage Authors, Manage Publishers, Manage Roles, Manage Exclusives, Manage Eras, Manage Series, Manage Collection Customizations
   - No search results: Add `entity` workflow
       - Update static `sideprop` from `Name` to `entity name`


## Profile Page

- [ ] Get better SVG icons for Affiliations (48px max dimension)
    - Need to work with Light and Dark modes
- [ ] Alphabetical sort order for Affiliations (left to right)

## Archive Page

- [ ] Filter input should use `sideprops` = Enter at least 3 characters
- [ ] Use client side filtering


## Collection Page

- [ ] Book details modal the [Close] button should have an outline
- [ ] Remove from collection modal should have buttons arranged [Remove][Cancel]
- [ ] [Add configurable sort order](https://github.com/swbooksmugglers/swbs-issue-tracker/issues/21)
- [ ] Update layout of the Filter modal
    - Use `sideprops` for each filter option
    - Dropdown options should say `Any` if no option is selected

```
Filter
---
Search
Signed | Reading Status
Publisher | Book Type
Series | Sub-series
Era | Continuity
Exclusive | Limited Edition Type
Customizations (multi-select)

[Apply][Clear][Cancel]
```

## Home Page

- [x] Recent Additions: Multi-author books crowd the cell, use the `+ X more...` pattern

## Search Results Page

- [x] Added a streamlined Read Only ISBN Import for users
    - This also included a checkbox (checked by default) to also add to the user's collection
- [x] Update layout of the Filter modal
    - Use `sideprops` for each filter option
    - Dropdown options should say `Any` if no option is selected

```
Filter
---
Search
Signed (checkbox)  <- but keep 3 options, so it's a Select
Publisher | Book Type
Series | Sub-series
Era | Continuity
Exclusive | Limited Edition Type

[Apply][Clear][Cancel]
```

## Support Modal

- [ ] All input fields need to use static `sideprops` current copy is correct

## About Modal

- [ ] [Finalize content & versioning](https://github.com/swbooksmugglers/swbs-issue-tracker/issues/9)
    
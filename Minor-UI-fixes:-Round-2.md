# Minor Tweaks

## Universal

- [x] Update `Book type` to `Format`

## Admin Page

### User Management

- [x] Move `Add User` button to the same row as the Filter input on the Users datatable, have the button aligned right
- [x] Users Datatable Filter input should use client side filter (like Search Results Filter input)
- [x] The filter input `slotprops` should use "Enter at least 3 characters"
- [x] Delete User modal should have buttons arranged [Delete][Cancel]
- [x] Delete icon needs "Delete user" tooltip

### Audit Log
- [x] ~~Audit Log Datatable Filter input should use client side filter (like Search Results Filter input)~~ after review decided it was better to use server side filtering for this use case
- [x] Audit Log detail modal the [Close] button should have an outline
- [x] The filter input `slotprops` should use "Enter at least 3 characters"

### Archive Import

- [x] Organize buttons by Alphabetical sort
- [x] Book form modal use `slotprops` for each option
   - Used in ISBN Import & Manage Books

### Archive Management

- [x] Organize buttons by Alphabetical sort
- [x] Manage Authors, Manage Books, Manage Publishers, Manage Roles
   - Use static `slotprops`
- [x] Manage Exclusives
   - Use static `slotprops` = Enter at least 3 characters
- [x] Manage Eras
   - Use static `slotprops` = Enter at least 3 characters
- [x] Manage Series
   - [x] ~~Remove the sort order index~~ REJECTED: we may want to apply a sort order to series
   - [x] Use static `slotprops` = Enter at least 3 characters
- [ ] Manage Sub-series
   - [x] Use static `slotprops` = Enter at least 3 characters
   - [x] NOT APPLICABLE ANYMORE: Search success: results table should only show sub-series, not series: sub-series
   - Search no results: Add sub-series workflow
       - [x] ~~Use static `slotprops` for Series~~ uses the autocomplete component - follows our standard ux pattern
       - [x] Update sub-series static `slotprops` from `Name` to `Sub-series`
- [x] Manage Collection Customizations
   - Use static `slotprops` = Enter at least 3 characters
- [x] Manage Authors, Manage Publishers, Manage Roles, Manage Exclusives, Manage Eras, Manage Series, Manage Collection Customizations
   - No search results: Add `entity` workflow
       - Update static `sideprop` from `Name` to `entity name`


## Profile Page

- [x] Get better SVG icons for Affiliations (48px max dimension)
    - Need to work with Light and Dark modes
- [x] Alphabetical sort order for Affiliations (left to right)

## Archive Page

- [x] Filter input should use `slotprops` = Enter at least 3 characters
- [x] Use client side filtering


## Collection Page

- [x] Book details modal the [Close] button should have an outline
- [x] Remove from collection modal should have buttons arranged [Remove][Cancel]
- [x] [Add configurable sort order](https://github.com/swbooksmugglers/swbs-issue-tracker/issues/21)
- [x] Update layout of the Filter modal
    - Use `slotprops` for each filter option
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
    - Use `slotprops` for each filter option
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

- [x] All input fields need to use static `slotprops` current copy is correct

## About Modal

- [ ] [Finalize content & versioning](https://github.com/swbooksmugglers/swbs-issue-tracker/issues/9)
    
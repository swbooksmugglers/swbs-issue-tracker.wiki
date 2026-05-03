# Minor Tweaks

## Admin Page

- [ ] Move `Add User` button to the same row as the Filter input on the Users datatable, have the button aligned right
- [ ] Users Datatable Filter input should use client side filter (like Search Results Filter input)
- [ ] Delete User modal should have buttons arranged [Delete][Cancel]
- [ ] Audit Log Datatable Filter input should use client side filter (like Search Results Filter input)
- [ ] Book form modal use `sideprops` for each option
- [ ] Manage Series, remove the sort order index

## Collection Page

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
    
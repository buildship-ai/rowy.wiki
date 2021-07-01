# Proof of Concept ✅

## Initial fields:

- [x] checkbox (boolean)
- [x] simple text (string)
- [x] email (string)
- [x] phone (string)
- [x] url (string)
- [x] Number (number)
- [x] long text (string)

## Functionality:

- [x] Create Tables (Primary collections)
- [x] Create columns (fields)
- [x] Create rows(documents)
- [x] Edit cells
- [x] Authenticate
- [x] Delete rows

# MVP ✅

## additional fields:

- [x] single select(string)
- [x] Multiple select(array of strings)
- [x] date(Firebase timestamp)
- [x] time(Firebase timestamp)
- [x] file (single)
- [x] image (single)
- [x] single select reference(DocReference)
- [x] multi select reference(DocReference)
- [x] rating

## Functionality:

- [x] Delete columns
- [x] Edit columns
- [x] Fixed column
- [x] Hide/Show columns
- [x] resizable column
- [x] keyboard cell navigation
- [x] column / table Create/edit 
- [x] import csv to table

# V1

## additional fields:

- [x] json
- [x] file (multi)
- [x] image (multi)
- [x] Percentage(number)
- [x] Slider (number)
- [x] Table (Document[])
- [x] Rich Text (html string)
- [x] Callable buttons
- [x] meta fields:
  - [x] createdAt
  - [x] createdBy
  - [x] updatedAt
  - [x] updatedBy

## Functionality:

- [x] Sort rows
- [x] reorder columns
- [x] Auto suggest columns based of existing docs
- [x] Locked columns
- [x] SubCollection tables
- [x] Permissions
- [x] Duplicate columns
- [x] Filter columns:
  - [x] equals to
  - [ ] Starts with
  - [x] contains
- [x] Export tables to csv
- [x] Dialog View of a row(SideDrawer)
- [ ] Import CSV by matching with primary unique key column

# V+

## Additional Fields:

- [ ] currency
- [x] Derivative
- [ ] count(docs in collection)
- [ ] index(number)
- [x] Duration (ss/hh/mm/dd) 


## Functionality:

- [ ] Themes
- [ ] Table templates
- [x] multi auth
- [ ] Table view only mode
- [ ] Make a toggle switch to allow single/multi
  - [ ] Image
  - [ ] File
  - [ ] Reference
  - [ ] Select
- [ ] Mark primary/unique columns
- [ ] Webhooks
- [ ] Firestore Rules automation
- [ ] ft-build: configurable memory/timeout/env

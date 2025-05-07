<!--

Template. Keep at top

## version-number

### 🎉 New features

- Type here...

### 🖌️ Style fixes

- Type here...

### 🐞 Bug fixes

- Type here...

---

-->

## v2.11.0

### 🎉 New features

- `TimeTable` enhancements
  - Add `pending` row cell status
  - Automatically block the entire row if it has no entries and `rowMinTime` and `rowMaxTime` are not set
  - Handle slots in 15 minute intervals, automatically rounding non-standard times
  - Update left border colour

### 🐞 Bug fixes

- Check nullish refs
- Resolve React 18+ spread key warning in unit tests for `InputSelect`, `MultiSelect`, `NestedSelect`, and `NestedMultiSelect`

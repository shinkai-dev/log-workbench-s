# Changelog

## 1.0.2

- Fixed drag & drop not opening dropped log files.
- Fixed timestamps with comma millisecond separators (e.g. Python logging / log4j default format) failing to parse.
- Fixed time-only logs being displayed shifted by the local timezone offset.
- Fixed the "showing first 20,000 rows" notice never appearing when results are truncated.
- Fixed CSV cells starting with =, +, -, or @ being treated as formulas by spreadsheet applications.
- Fixed an empty slow-interval threshold marking every row as critical.
- Fixed a phantom empty row being counted when a file ends with a newline.
- Fixed timestamp range filtering dropping continuation lines (e.g. stack traces); they now follow the preceding entry.
- Fixed level detection flagging plain prose (e.g. "Error handling succeeded") as errors.
- Fixed log level sorting to use severity order instead of alphabetical order.
- Fixed the status bar not reporting CSV export failures.

## 1.0.1

- Added support for displaying surrounding log rows.

## 1.0.0

- Initial release.
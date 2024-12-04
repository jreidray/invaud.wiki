# /invaud/webapp/reports.py
These are all the reporting views. \_\_init\_\_.py defines the prefix to all the views as /reports/.

## /reports/ -> reportsView -> reports.html
Shows the list of available reports.

## /reports/extras/ -> extrasView -> extras.html
Uses database.overFound to show all the items found multiple times.

## /reports/incomplete/ -> incompleteView -> incomplete.html
Uses database.underRoom to show all rooms with unfinished audits.

## /reports/misplaced/ -> misplacedView -> misplaced.html
Uses database.wrongSpot to show items found in the incorrect room.

## /reports/missing/ -> missingView -> missing.html
Uses database.notFound to show all items that haven't been found.


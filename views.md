# /invaud/webapp/views.py
This is the default (root) views for Invaud. 

## / -> homeView() -> home.html
Uses database.homeScreen to peek at audit progress. Creates 2 svg elements to visually show progress, and has buttons linking to other pages.

## /ingest/ -> ingestView() -> ingest.html
Has the form for ingest file upload.

## /ingestSuccess/ -> ingestSuccess() -> ingestSuccess.html
POST a .csv to database.ingest, and show how many were successfully added.

## /reset/ -> resetConfirmation() -> reset.html
Shows reset options and warnings.

## /auditReset/ -> auditReset() -> resetSuccess.html
Calls database.auditReset

## /dbReset/ -> dbReset() -> resetSuccess.html
Calls database.resetDB

## /room/ -> roomView -> room.html OR views.roomAudit IF POST
Has the form to ask what room you are auditing. If you POST a room name, it redirects to /room/<room>.

## /room/\<room\>/ -> roomAudit -> roomAudit.html
Shows what items have / haven't been found in the room yet. If POST, executes the found item into the db.

## /item/ -> itemView -> item.html OR views.itemAudit IF POST
Has the form to ask what item you are inquiring about. If POST, redirects to /item/<item>/

## /item/\<item\>/ -> itemAudit -> itemAudit.html
Queries about the given item, and if POST with a room name, sets that items roomFound to said room. 

## divByZero(numer,denom) -> result
Percentage division for the SVG graphics with div by zero protection.

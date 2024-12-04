# /invaud/webapp/database.py

Sets up and queries the SQLite3 database. `table` is the sole 'items' table in the database; refer to the [README](../) for description on the columns. ***`DB` is the SQLite3 object, and `db` is the SQLite3.cursor object.***

## init() -> DB, db
Checks if database exists by `isfile` and connects to it. If not, creates and initializes the table. Returns DB and db.

## homeScreen(db) -> [itemTodone, itemTotal, roomTodone, roomTotal]
Queries the db for how many items have been found, how many items there are.

Creates a dictionary `rooms` where `rooms[room] = [# found, # expected]` from each item in the db, then counts # of rooms where accounted >= total versus total # of rooms.

## manualIngest(DB, db) -> None
Redundant CLI method to ingest a .csv file into the db.

## ingest(file) -> count
`file` is a binary mode file passed from the webserver in a POST. Writes a temporary file so as to reopen in text/csv mode. Takes the negative count of items currently in db, commits all lines to db skipping empty lines, and adds the total count of items in the db (to show how many successful additions there were). Commits and closes the db; closes and deletes the tempfile. 

## resetAudit(db) -> None
Resets the 'nonpersistent' values for a new audit. 

## resetDB(db) -> None
Deletes ALL items from the table.

## roomAudit(db, room) -> [todo[]], [todone[]]
Queries the items that haven't been found in a room, and the items that have been found there or should be there.

## notFound(db) -> [items[]]
Queries for the items that have not been found.

## overFound(db) -> [items[]]
Queries for the items that have been found multiple times.

## underRoom(db) -> [roomList[]]
Gets all items from the db and creates a `rooms[room] = [accounted, total, last_datetime]` dictionary with all rooms and their complete/total item counts. For each room, if the accounted doesn't match the total (over or under), append to roomList to return. 

## wrongSpot(db) -> [items[]]
Queries for all items where the roomFound doesn't match the expected room.
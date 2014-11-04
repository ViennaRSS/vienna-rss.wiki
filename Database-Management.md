Vienna uses a singleton Database object to manage access to the database. The following code obtains a reference to the database object:

`Database * db = [Database sharedDatabase];`

The database management code is in both database.h and database.m in the Vienna source code.

The process of obtaining the reference may cause the database object to be initialised and a message panel to be displayed if any errors are encountered. Thus Vienna intentionally obtains a reference when it initialises the UI as so to control the point at which the database initialisation itself occurs.

The process of initialising the database object is as follows:

1. Vienna obtains the name and path of the database file from the preferences via the DefaultDatabase setting. This setting can be used to locate the database in a folder other than the default.
2. Vienna checks that the database folder itself is present and creates it otherwise. If it cannot create the folder, it reports an error and sets the database reference to NIL.
3. Vienna calls SQLite to open the database. If this fails, it reports an error and exits.
4. It then queries the Info table for the version field. If this returns no results then it assumes the database is empty.
5. It then checks whether the version is equal to or greater than the minimum supported version. If it is less, it reports via an error panel that it does not recognise the database format.
6. Otherwise if the version is less than the current supported version, it prompts the user whether they want to upgrade the database or create a new database in the current format.
7. Whether the user elects to upgrade or create a new database, it saves a copy of the old database in the same folder as the current one but with the “.bak” extension appended to the database file name.
8. If the user elects to create a new database, it simply deletes the current one after the backup.
9. If creating a new database, it tries to create the Info table. If this fails due to a `SQLITE_LOCKED` error then it assumes the user is trying to create the database on a remote network folder. This isn’t supported by the version of SQLite that ships with Vienna 2.0 so Vienna reports an error panel and prompts the user to find an alternative location for the database. Once it has the new location, it tries to create the database there and repeats the process of creating the Info table. If this new location still reports `SQLITE_LOCKED`, it goes through the same error panel motions again.
10. Assuming that the Info table is successfully created, it creates all the other tables and the index, and then it stamps the database version into the Info table.
11. As part of creating the schema, it also creates the initial smart folders: "Marked Articles", "Unread Articles" and "Today's Articles". It also creates the Trash folder.
12. If Vienna needs to upgrade the database, it uses the current database schema version to determine what tables need to be modified.
13. Finally, it updates the last_opened field in the Info table. If this fails then it assumes the database is read-only. It sets an internal flag that the rest of Vienna uses to constrain what the user can do in the current session (i.e. no actions that would write to the database are allowed).

By the time the database has been fully initialised, Vienna can now start querying against the database object.

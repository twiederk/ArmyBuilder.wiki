# SQLite
* To export database
  * ``sqlite3 your_database_name.db .dump > output.sql``
* To export only the schema without data:
  * ``sqlite3 your_database_name.db ".schema" > schema.sql``
* To export a specific table:
  * ``sqlite3 your_database_name.db ".dump table_name" > output.sql``

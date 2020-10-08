## Development

Coding standards:
  - 90 character line length limits
  - Double-quote for all strings
  - Double-hash section header comments
  - No punctuation for single line comments
  - Punctuation in multi-line hash comments and all docstring comments
  - Imports in order of lowest to highest level

Filesystem standards:
  - Config files in JSON stored in /config
  - Database files stored in /db and backed up in /db/backup
  - All databases must use SQLite using SqliteDict and use .sql extension
  - All base extension cogs must go in the root folder
  - All addon plugins (cogs) must go in the /plugins folder
  - Any official plugin must add requirements to the requirements.txt file
    - All official plugins must only use resources provided in direct code or through pip
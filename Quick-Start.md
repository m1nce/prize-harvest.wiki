A limited version of the database is available in `data/box_scores.sql`. This data is optimized to be used on PostgresSQL and the following steps must be followed to ensure flawless data dump into your local system. 

**Note:** It is assumed that:
* PostgreSQL is already installed to your computer.
* The repository has already been cloned.

## Steps:

1. Open a Terminal or Command Prompt: 
* On Windows, open Command Prompt or PowerShell.
* On MacOS or Linux, open Terminal.

2. Navigate to the directory containing the `.sql` file: 

Use the `cd` command to change to the directory where the `.sql` file is located. If this repository is cloned to your home directory, here is an example (if the repository has been cloned elsewhere, ensure that you navigate to the correct directory):
```bash
cd prize-harvest/data
```

3. Use the `psql` command to import the data: 

The basic syntax to import a `.sql` file into a PostgreSQL database is:
```bash
psql -h hostname -p port -U username -d database_name -f file.sql
```
Here's what each parameter means:
* `-h hostname`: The hostname of the PostgreSQL server (default if `localhost`).
* `-p port`: The port number on which PostgreSQL is running (default is `5432`).
* `-U username`: The username to connect to the database (default is `postgres`).
* `-d database_name`: The name of the database into which the data will be imported (`box_scores` is recommended`).
* `-f file.sql`: The path to the `.sql` file to be imported (in this case, `box_scores.sql`).

4. Example command: 
```bash
psql -h localhost -p 5432 -U postgres -d box_scores -f box_scores.sql
```

5. Enter password: 

If prompted, enter the password for the PostgreSQL user.
You may find that you need to stop or start your database server. You could try either of these to see if an instance of the DB server is running:

    ps auxwww | grep postgres
    pg_ctl -D /usr/local/var/postgres status

Regardless of whatever the result of those commands is though, you could just try issuing a hard stop and then a start and see what happens with that

    pg_ctl -D /usr/local/var/postgres stop -s -m fast
    pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start


After you start PostgreSQL from the command line, usually with the "psql" 
command, you'll need to enter "slash commands" at the postgres prompt.
Here is a quick list of commands you'll use all the time.

<dl>
<dt><strong>List databases</strong></dt>
<dd><pre>postgres=# \l</pre></dd>

<dt><strong>Create database</strong></dt>
<dd><pre>postgres=# CREATE DATABASE [databasename] WITH OWNER [databaserole] ENCODING 'UTF8';</pre></dd>

<dt><strong>Grant privileges to new user</strong></dt>
<dd><pre>postgres=# GRANT ALL PRIVILEGES ON DATABASE [databasename] TO [databaserole];</pre></dd>

<dt><strong>Connect to database</strong></dt>
<dd><pre>postgres=# \c [databasename]</pre></dd>

<dt><strong>List tables in connected database</strong></dt>
<dd><pre>postgres=# \dt</pre></dd>

<dt><strong>List columns on table</strong></dt>
<dd><pre>postgres=# \d [tablename]</pre></dd>

<dt><strong>Create table</strong></dt>
<dd><pre>postgres=# CREATE TABLE CUISINE_CODE(CODE CHAR(20), CODEDESC VARCHAR(200));</pre></dd>

<dt><strong>Load data into table</strong></dt>
<dd><pre>postgres=# COPY [temp_table] FROM '/path/to/file/WebExtract.txt' DELIMITER ',' CSV;</pre></dd>

<dt><strong>Save table query results to a file</strong></dt>
<dd><pre>postgres=# COPY (select * from [tablename]) TO ''/path/to/file/[tablename].csv' With CSV DELIMITER ',';</pre></dd>

<dt><strong>Execute query file from CLI</strong></dt>
<dd><pre>$ psql -h [host] -d [databasename] -U [username] -p [port] -a -q -w -f [filename].sql

<dt><strong>Backup database</strong></dt>
<dd><pre>$ pg_dump --no-privileges --no-owner --no-reconnect -U [username] [databasename] -Fc &gt; backup.dump</pre></dd>

<dt><strong>Restore database</strong></dt>
<dd><pre>$ pg_restore -d [databasename] &lt; backup.dump</pre></dd>

(The database will not be created by this command, you must create it yourself from before executing psql)

<dt><strong>Delete a table</strong></dt>
<dd><pre>postgres=# DROP TABLE [tablename]</pre></dd>

<dt><strong>Delete a database</strong></dt>
<dd><pre>postgres=# DROP DATABASE [databasename];</pre></dd>
</dl>

===
This is where migrations live. Migrations are how you change the 
<b>structure</b> of the database. For example: you have a user model, and that 
user model contains certain fields. These fields are stored as columns in a 
'Users' table in the database. You can view the current database structure in 
<i>db/schema.rb</i>.

Migrations are created by running the following command:
<p><code">&emsp;rails g migration MigrationName</code></p>

• <b>DO NOT</b> ever change the <i>db/schema.rb</i> file 
directly. It won't work, and it will mess things up. If you want to change the 
database, you must create a migration, <b>even for small changes</b>. 

• <b>DO NOT</b> create the migration file manually; the file names are generated 
with timestamps, which is how Rails knows in which order to run the migrations.

• <b>DO NOT</b> ever delete or modify migrations. Again, it messes things up.

New migrations are applied to the database by executing the following command:
<p><code>&emsp;rake db:migrate</code></p>
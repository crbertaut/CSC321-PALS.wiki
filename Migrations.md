### [_db/migrate/*_](../tree/master/db/migrate)
This is where migrations live. Migrations are how you change the **structure** of the database. For example: you have a user model, and that user model contains certain fields. These fields are stored as columns in a 'Users' table in the database. You can view the current database structure in _db/schema.rb_.

Migrations are created by running the following command:

```
   rails g migration MigrationName
```

New migrations are applied to the database by executing the following command:

```
   rake db:migrate
```

• **DO NOT** ever change the _db/schema.rb_ file directly. It won't work, and it will mess things up. If you want to change the database, you must create a migration, **even for small changes**. 

• **DO NOT** create the migration file manually; the file names are generated with timestamps, which is how Rails knows in which order to run the migrations.

• **DO NOT** ever delete or modify migrations, **except** using `rollback` (see below). Again, it messes things up.

If you make a mistake and need to undo one or more recent migrations, you can use the command:

```
   rake db:rollback
```
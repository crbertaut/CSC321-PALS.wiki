### [_db/seeds.rb_](../tree/master/db/seeds.rb)
Seeds are how you change the **information** in the database.

To 'seed' the database (create the records specified in _db/seeds.rb_), 
execute the following command:

```
   rake db:seed
```

Note that if the database has previously been seeded, this command **won't work** because identical information already exists in the database. You will instead need to run:

```
   rake db:reset
```

which wipes the database, then re-runs all migrations and seeds.
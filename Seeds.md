Seeds are how you change the <b>information</b> in the database.

To 'seed' the database (create the records specified in <i>db/seeds.rb</i>), 
execute the following command:
<p><code>&emsp;rake db:seed</code></p>
Note that if the database has previously been seeded, this command <b>won't 
work</b> because identical information already exists in the database. You will
instead need to run:
<p><p><code>&emsp;rake db:reset</code></p></p>
which wipes the database, then re-runs all migrations and seeds.
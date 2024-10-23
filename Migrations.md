# Database Migrations

To manage the tables needed for digital care this project is using [https://phinx.org/](Phinx) to create table migrations and to seed data.

The process for creating migrations is:
- vendor/bin/phinx create MyNewMigration
- This will create a migration in the folder `/db/migrations` and will prefix the name with a timestamp
- The order of these migrations is stored in a DB table called `phinxlog`

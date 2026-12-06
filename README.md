# Municipal public services database

A PHP and MySQL coursework project for exploring how French regions, municipalities and local services relate. The reporting page shows counts alongside school and service queries. With the supplied seed data, it starts with **18 regions, 0 municipalities and 25 children**.

[Open the entity–relationship diagram](Diagramme_EA_Diagramme.pdf) to inspect the design. The [SQL file](bd.sql) implements the simplified model used by the site.

## Run locally

Use PHP with the mysqli extension and a local MySQL database. Create an empty database named `services_demo` and give a local user access. The seed script drops and recreates its project tables, so use a dedicated database. From a MySQL client opened in the repository root, run:

```sql
USE services_demo;
SOURCE bd.sql;
SELECT COUNT(*) FROM REGION;
```

The query returns `18`. In your local copy of `inc/config-bd.php`, set `SERVEUR`, `UTILISATRICE`, `MOTDEPASSE` and `BDD` for that database. Example values are `127.0.0.1`, `demo_user`, `example_only` and `services_demo`. Keep your local credentials out of commits.

Run `php -S 127.0.0.1:8000` from the repository root and open the [reporting page](http://127.0.0.1:8000/?page=afficher).

## Municipality import

The [integration query](modele/modele.php) reads rows for region code 84 from a separate MySQL table called `dataset.Communes`. This table must be supplied separately with the column order expected by `Integration()`. The initial reporting counts above come from the bundled seed.

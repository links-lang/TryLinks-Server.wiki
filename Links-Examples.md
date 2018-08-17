The following document explains how to set up a constantly running web server with Links examples as one can run individually as explained in [links installation instructions](https://github.com/links-lang/links/blob/master/INSTALL).

All the examples are already included in links package under a directory `$HOME/.opam/SWITCH_VERSION/share/links/examples`. Having moved to that director, one can run a web server with all the examples (also involving database) by executing a command:

```
linx -m --config=/custom/config/file -path=examples:examples/games:examples/dictionary examples/webserver/examples.links
```

A custom config file is required to set up the connection to the database. We create a new postgresql user `linksexamples` who will have access only to databases related to these examples (not to allow them to temper with databases used in TryLinks).

A new config file looks as follow:
```
jsliburl=/lib/
jslibdir=/home/arek/.opam/4.06.0/lib/links/js
database_driver=postgresql
database_args=localhost:5432:linksexamples:<linksexamples-password>
```
where jslibdir may differ depending on where Links has been installed. This file comes from a Digital Ocean server set up initially for TryLinks.

The instructions in the Links installation doc describe how to set up a database provided they are run by user tied to the unix account. As we have a separate user for the examples, one can run a following script to create a new user and databases required for these examples, and then populate them and grant necessary privileges to `linksexamples`.

Create a script in `$HOME/.opam/SWITCH_VERSION/share/links/examples/dbsetup` and run it. Assuming `postgres` is a superuser, the script looks as follow:
```
#!/bin/bash
psql -U postgres -c "CREATE USER linksexamples WITH LOGIN ENCRYPTED PASSWORD <linksexamples-password>"
for f in `ls *.sql`; do createdb -U postgres ${f%.sql}; done
for f in `ls *.sql`; do psql -U postgres ${f%.sql} < $f; done
for f in `ls *.sql`; do psql -U postgres -c "GRANT ALL ON DATABASE ${f%.sql} TO linksexamples"; done
for f in `ls *.sql`; do psql -U postgres -d ${f%.sql} -c "GRANT ALL ON ALL TABLES IN SCHEMA public TO linksexamples; GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA public TO linksexamples;"; done
```
You may be asked for the password for a `postgres` user multiple times depending on the postgresql settings.


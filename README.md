# EvaluationJava - Training Sales App

A Java console application for browsing and selling training courses. It was developed as a business evaluation project with a MariaDB database and a layered architecture.

## Features

| Role | Actions |
| --- | --- |
| Visitor | Browse, search and filter the course catalogue, create an account or sign in |
| Signed-in user | Manage a cart, place an order with client details and consult order history |
| Administrator | Open the admin menu to view, add, update and delete courses |

## Technologies and structure

- Java 17 recommended for this checkout; the code uses modern switch syntax and does not compile under Java 8.
- MariaDB with JDBC. Connector/J 2.3.0 is included in `lib/`.
- `src/application/`: console menus and entry point; `src/business/`: business logic; `src/dao/`: data access; `src/entity/`: domain objects.
- `src/config/` and `resources/`: database configuration.

## Setup

1. Clone the repository and open it in IntelliJ IDEA with JDK 17. If the JDBC dependency is unresolved, add `lib/mariadb-java-client-2.3.0.jar` as a project library.
2. Import [`doc/SQL/ScriptSQL.txt`](doc/SQL/ScriptSQL.txt) using a MariaDB account allowed to create the database. The script creates `training_sales_db` and inserts sample rows. **It does not create the application’s database account.** Use a local account with appropriate rights on that schema.
3. Set `db.url`, `db.user` and `db.password` in your local `resources/database.properties`. Keep `db.driver=org.mariadb.jdbc.Driver` and do not commit credentials. Ensure `resources/` is on the runtime classpath.
4. Run `application.MainApp` from IntelliJ.

### Command line (Bash)

```bash
javac -encoding UTF-8 -d out -cp 'lib/*' $(find src -name '*.java')
java -cp 'out:resources:lib/*' application.MainApp
```

On Windows use semicolons between runtime classpath entries: `out;resources;lib/*`.

## Manual verification

From the visitor menu, browse or search for a course. Sign in with a local test account, add a course to the cart, place an order and check the history. Use an admin account to verify the separate course management menu. The repository does not include an automated test suite.

## Documentation

- [Functional specifications](doc/Specs.pdf)
- [Use case diagram](doc/01-UseCase/UseCase.png) and [class diagram](doc/02-Class/Class.png)
- [Order sequence](doc/03-Sequence/1-OrderSequence.png) and [conceptual data model](doc/04-MCD/mcdv3.png)

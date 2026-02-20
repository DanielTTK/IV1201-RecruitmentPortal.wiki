## Decision Log - In order of time

--------------------------------- V1 ---------------------------------

Create a monolithic architecture rather than microservice.

Develop and account for features (tasks) for higher grade.

Use postgreSQL.

Use Firebase for hosting and backend.

Use Thymeleaf to generate HTML content.

Use Jakarta library

Create UML Diagram in draw.io for team direction.

Setup the following git rules:
{
* Small, focused commits with clear commit messages.
* All developers shall create their own branch when implementing new features.
* All changes shall go through a pull request and one person needs to approve it.
* All architectural decisions will be documented in the GitHub Wiki.
Tasks will be created and assigned using GitHub Projects
}

Version 1 of the architecture shall use Java and Spring framework

Develop a backlog

Use Spring Boot and REST APIs

The build tool to use is Maven

All core functionality of the application is to be unit tested.

--------------------------------- V2 ---------------------------------

- All architectual decision are to be made in meetings with atleast 3 people involved. Meetings can be digital and via text if necessary.

- Assume 1:1 between user and application, meaning that a user can have at most one non-closed application at a time. Just like _availability_ and _competence_profile_ in the legacy DB, it would let _application_status_ be tied to _person_id_ aswell. It's not really conceptually an attribute of a person though, but it avoids lots of migration headaches since the other option is creating a whole new _application_ table.

- Architectual decisons adhere to unanimous agreeance of involved parties. Any developer can dispute any decision at any later time.

- Create a new database and migrate data. Transfer existing one into a separate schema.

- Keep Flyway migrations committed even after moving to Neon. This documents the DB design and migration approach for the customer. Also makes sure that the schema is schema reproducible in new environments.

- Enforce strict constraints only for non-legacy rows through partial constraints. New users must be consistent, legacy rows can remain incomplete until they upgrade.

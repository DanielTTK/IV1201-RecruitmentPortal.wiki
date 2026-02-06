This page includes logs of all decisons made by the team.

## Decisions
* All architectual decision are to be made in meetings with atleast 3 people involved. Meetings can be digital and via text if necessary.
* Architectual decisons adhere to unanimous agreeance of involved parties. Any developer can dispute any decision at any later time.

## Team & Workflow: 
All code is to be maintained in a single repository, following the workflow outlined below:
* Small, focused commits with clear commit messages.
* All developers shall create their own branch when implementing new features.
* All changes shall go through a pull request and one person needs to approve it.
* All architectural decisions will be documented in the GitHub Wiki. 
* Tasks will be created and assigned using GitHub Projects. 

## Application architecture 
Version 1 with Java and Spring framework, using a Monolithic architecture. 

## Frontend
Thymeleaf to generate HTML content. The frontend will be organized in layers, separating presentation logic from other concerns.

## Backend
Firebase for hosting and backend services. Spring Boot to implement business logic and expose REST APIs. Backend will interact with a PostgresSQL database and the architecture will be layered to separate data access, business logic, and presentation responsibilities.

## Layers 
There are different layers within the monolithic architecture that will be logical separations within the same codebase, where we have:
* Controller layer (REST controllers)
* Presentation layer, ( UI / frontend)
* Service layer (business logic), 
* DTO - Data access layer (persistence)

## Database 
Relational database using PostgreSQL
The application uses an existing relational database whose structure is defined and created by running a SQL script defining the pre-made database. The application is configured to connect to this database at runtime and does not manage database creation itself.

## Testing
All core functionality of the application is to be unit tested.

## Documentation / Comments
Using Javadoc standards for making easy and understandable code. 

## CSS styling
Fill out 

## Recruiters and applicants' view in the web page 
Two separate login pages. One for recruiters and one for applicants. The standard pages are for the applicants, and then there will be a button for recruiters to go to a separate login page. Separate recruiters from applicants

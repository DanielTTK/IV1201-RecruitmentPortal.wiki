## GitHub
To get started, work together in a shared branch at the beginning of the project. Each developer should create their own branch when implementing new features. All changes must go through a pull request, and at least one person needs to approve it before merging into the main branch. All architectural decisions should be documented in the GitHub Wiki. Tasks can be created and assigned using GitHub Projects and Trello. 

## Application architecture 
Version 1 with Java and Spring framework, using a Monolithic architecture. 

## Frontend and backend
Firebase for hosting and backend services. Thymeleaf to generate HTML content. The frontend will be organized in layers, separating presentation logic from other concerns.

## Layers 
There are different layers within the monolithic architecture that will be logical separations within the same codebase, where we have:
* Controller layer (REST controllers  
* Presentation layer, ( UI / frontend)
* Service layer (business logic), 
* DTO - Data access layer (persistence)

## Database 
Relational database using PostgreSQL

## Documentation / Comments
Using Javadoc standards for making easy and understandable code. 

This page includes logs of all decisions made by the team.

## Decisions
* All architectrual decision are to be made in meetings with at least 3 people involved. Meetings can be digital and via text if necessary.
* Architectural decisions adhere to unanimous agreement of involved parties. Any developer can dispute any decision at any later time.

## Team & Workflow: 
All code is to be maintained in a single repository, following the workflow outlined below:
* Small, focused commits with clear commit messages.
* All developers shall create their own branch when implementing new features.
* All changes shall go through a pull request and one person needs to approve it.
* All architectural decisions will be documented in the GitHub Wiki. 
* Tasks will be created and assigned using GitHub Projects. 

We're to have a dedicated tester that correction checks the code and creates extensive tests.
All developers are allowed to work and help in eachothers fields, but have responsibilities over their respective areas.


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
* All public and private functions, excluding simple getters/setters with no real constraints, are to be tested both in front- and backend.
* We are to have a dedicated tester, but each developer creates an issue when finished with functionality. This issue mentions all files that need to be tested.
* Acceptance testing is to be implemented with Selenium. Edge, Chrome, Firefox and Safari is to be tested using switch cases and Selenium.
* To simulate tests, MockMvc and in-memory Database (H2) is to be used.
* All edge cases and constraints are to be tested in aforementioned areas. 
* Traversal of data per-layer is to be tested. Main examples are HTTP POSTs of applications and user profiles.

## Documentation / Comments
Using Javadoc standards for making easy and understandable code. 

## Browser verification
For each major PR merged to main, a short manual test in the required browsers is performed.

The test verifies that:

- Pages render correctly
- Links and navigation work
- Forms can be filled in and submitted
- Validation messages appear
- Authenticated flows work
- No browser-specific layout or interaction issues block normal use

## CSS styling for the whole application

### Color scheme:
    Background: #f3f3f2
    Header: #acb4d9
    Footer: #4a5ba8
    Buttons: #5c68a1
    Buttons hover: #4a5ba8
    Text color: #0000000
    Admin pages: ##2a3a5d
    Admin buttons: #0f4c75
    Admin buttons hover: #0c3b5a
    Admin text color: #ffffff
    
### Fonts:
    Arial, sans-serif

### Header and footer:
    Fixed so that the header is always placed at the top of the page and the footer is always placed at the 
    bottom of the page. Extra padding is used to ensure that the context and the header/footer do not overlap. 

### Body:
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 20px;
    padding-top: 65px;
    padding-bottom: 0px;
    background-color: #f3f3f2;
    text-align: center;
    display: flex;
    flex-direction: column;
    min-height: 100vh;

### H1:
    color: #333333;

### Divs:
    margin-bottom: 15px;

### Labels:
    display: block;
    margin-bottom: 5px;
    font-weight: bold;
    color: #333;
    text-align: middle;
    max-width: 320px;
    margin-left: auto;
    margin-right: auto;

### Inputs:
    padding: 10px;
    width: 300px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 14px;

    input:focus{
        outline: none;
        border-color: #4a5ba8;
        box-shadow: 0 0 5px #4a5ba8;
    }

### Paragraphs "p":
    margin: 5px;

### Input type radio:
    width: auto;
    padding: 0;
    border: none;
    cursor: pointer;
    width: 20px;
    height: 20px;

    radio-group {
       display: flex;
       justify-content: center;
       gap: 60px;
       margin-bottom: 15px;
    }

    radio-option {
       display: flex;
       flex-direction: column;
       align-items: center;
       gap: 10px;
    }

    radio-option label {
       max-width: none;
       margin: 0;
    }

    radio-option input[type="radio"] {
       margin: 0;
    }

### Textareas:
    padding: 10px;
    width: 300px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 14px;
    resize: vertical;
    min-height: 100px;
    
    textarea:focus {
        outline: none;
        border-color: #4a5ba8;
        box-shadow: 0 0 5px #4a5ba8;
    }

### Buttons:
    padding: 10px 20px;
    background-color: #5c68a1;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 16px;

    button:hover {
        background-color: #4a5ba8;
    }

### Rows:
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px; 
 
    row label {
        margin: 0 5px;
    }

### Header:
    background-color: #acb4d9;
    display: flex;
    align-items: center;
    gap: 15px;
    padding-left: 15px;
    padding-right: 15px;
    padding-right: 15px;
    margin: 0;
    width: 100%;
    position: fixed;
    top: 0;
    left: 0;
    box-sizing: border-box;

    .header div {
        margin-bottom: 0;
    }

    .header a {
        background-color: #acb4d9;
        color: black;
        text-decoration: none;
    }

    .header a:hover {
        font-weight: bold;
    }

    .header h3 {
        text-align: center;
    }

    .header .login {
        margin-left: auto;
    }

    .header p {
        color: black;
        margin: 0;
    }

### Footer:
    padding: 10px;
    text-align: center;
    background-color: #4a5ba8;
    margin: 0;
    box-sizing: border-box;
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;

### Home page:
    font-size: 18px;
    line-height: 1.6;
    color: #555;
    margin-top: 15px;

### LoginAdmin:
    color: white;
    background-color: #1d254d;

    .loginAdmin h1 {
        color: white;
    }

    .loginAdmin input {
        background-color: #2a3a5d;
        color: white;
        border: 1px solid white;
    }

    .loginAdmin label {
        color: white;
    }

    .loginAdmin button {
        background-color: #0f4c75;
        color: white;
    }

    .loginAdmin button:hover {
        background-color: #0c3b5a;
        color: white;
    }

## Recruiters and applicants' view in the web page 
Two separate login pages. One for recruiters and one for applicants. The standard pages are for the applicants, and then there will be a button for recruiters to go to a separate login page. Separate recruiters from applicants

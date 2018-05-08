# Catalog of Files

This page serves as a directory for the various files in the Luther Course Proposal project. Here we list a selection of the various files and the functions each file serves in the project.

## Backend
* `ApcController.java` - The main file for the backend. Defines the structure of the API and the various GET and POST requests that can be made. This is where requests are received and redirected to the Data Access Object.
* `ApcDao.java` - Defines the _Data Access Object_ for the project. Unlike `ApcController.java`, wich merely routes requests to the appropriate functions in the DAO, the DAO is resposible for actually executing the requests. The DAO handles the various requests made by the frontend. Builds and returns JSON responses for client-side use. Also parses JSON objects for use in MongoDB.
* `ApcUser.java` - Manages authentication of users. Integrated with LDAP.

## Frontend
### Controllers
* `app.js` - Main controller for front end. Defines events for proposal editing, such as PROPOSAL_ADDED and PROPOSAL_REMOVED, and initializes the project. Defines window panes on dashboard and _retreves all information in database at startup_. Defines `mainCtrl`.
* `app.config.js` - Defines routing for project and associates controllers with routes. Look here to determine which controllers match to which templates.
* `archives.js` - Handles archival of proposals. Inactive until proposal database is imported from registrar's SQL dump to the Mongo database.
* `course.js` - Handles all functionality related to courses. Used for displaying course cards on dashboard and for displaying course information on course information page. Also handles the display of proposal-related information on dashboard and course information page. Responsible for the generation printer-friendly pages as well as the deletion of proposals and courses.
* `dashboardModule.js` - Responsible for defining the behavior of the various panels on the dashboard. Responsible for implementing the sorting and filtering functionality found in each pane.
* `dataServ.js` - Handles the submitting of requests to the backend via the API defined in the Java source. Returns any relevant response or raises errors.
* `forum.js` - Defines the behavior of the comment panels found on proposal information pages.
* `login.js` - Handles the authentication of users at the login page.
* `nav.js` - Defines the behavior of the nav bar located at the top of the website at all times. This includes the definition of the Angular.js directive used to represent the nav bar as well as the filtering function used to narrow the user's search.
* `proposal.js` - Handles the creation and editing of proposals, including any and all relevant form validation. Uses database-driven general education requirements.
* `user.js` - Handles the user's preferences page. Allows users to specify their department and allows administrators to edit user permissions.

### Libraries
* `angular`/`angular-route` - Standard angular libraries. Used to define structure and behavior of front end.
* `bootstrap` - Used to dynamically style the front end for desktop/laptop and mobile.
* `jquery` - Standard jquery library.
* `pdfmake` - Used to generated PDFs on the client's side, allowing for printer-friendly printing.

### Templates
* `btn-menu.html` - Defines hamburger menu containing Approved and Reject options found throughout project.
* `confirmation-popup.html` - Defines modal appearing when trying to reject/delete a proposal.
* `course-deletion-popup.html` - Defines modal appearing when tring to delete a course.
* `course-forum.html` - Defines comment panel appearing in proposal information page.
* `course-info.html` - Defines the course/proposal information page accessible by clicking on course/proposal name.
* `course.html` - Defines the course cards as they appear on the dashboard.
* `edit-proposal.html` - Defines proposal edit page. Does NOT handle course deletion proposals.
* `navbar.html` - Defines navbar visible on every page.
* `preferences-modal.html` - Defines the modal for editing preferences.
* `user-profile.html` - Defines the user profile page.

## Miscellaneous
* `bin/add_geneds_db.sh` - Add existing general education requirements to the database.
* `bin/populate_db.sh` - Flush and add existing courses and general education requirements to database.
* `bin/populate_mock_db.sh` - Add some mock proposals to the database.
* `favicon.ico` - A dummy favicon added to the project. Unused, but necessary for the project to run correctly on Firefox due to a bug in the implementation of favicons.
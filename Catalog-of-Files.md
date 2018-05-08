# Catalog of Files

This page serves as a directory for the various files in the Luther Course Proposal project. Here we list a selection of the various files and the functions each file serves in the project.

## Backend
* `ApcController.java` - The main file for the backend. Defines the structure of the API and the various GET and POST requests that can be made. This is where requests are received and redirected to the Data Access Object.
* `ApcDao.java` - Defines the _Data Access Object_ for the project. Unlike `ApcController.java`, wich merely routes requests to the appropriate functions in the DAO, the DAO is resposible for actually executing the requests. The DAO handles the various requests made by the frontend. Builds and returns JSON responses for client-side use. Also parses JSON objects for use in MongoDB.
* `ApcUser.java` - Manages authentication of users. Integrated with LDAP.

## Frontend
### Controllers


### Templates


### Miscellaneous
* `favicon.ico` - A dummy favicon added to the project. Unused, but necessary for the project to run correctly on Firefox due to a bug in the implementation of favicons.
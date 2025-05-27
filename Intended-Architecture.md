![Systemarkitektur](images/architecture.png)

The project: [https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator](https://gitlab.lnu.se/1dv613/student/ij222pv/projects/geocreator)

The Controller is implemented in `src/server/controllers` and is the part of the system that handles communication between the user interface and the model. This part of the system is written in Typescript and uses Express.js to handle HTTP requests.

The Model is implemented in `src/server/models` and is the part of the system that handles database interaction and business logic. This part of the system is written in Typescript and uses mongoose to handle database interaction.

The View is implemented in `src/server/views` and is the part of the system that handles the user interface. This part of the system is written in ejs.

The database uses MongoDB and is hosted on the same server as the application.

Client code is implemented in `src/client` and is the part of the system that handles the user interface. This part of the system is written in HTML, CSS, and Typescript.

Below is documentation for all of TutorBase's API endpoints for internal use, from `master`.

***
### **/api/catalog**
* **GET** `/` → Get all Subject objects\
    _Params_: `None`

* **GET** `/courses` → Get all Course objects\
    _Params_: `None`

* **GET** `/courses/:subject_id` → Get all Course objects with a specific Subject ID\
    _Request Query_:\
    `subject_id: ObjectID`

* **POST** `/` → Create a new Subject object\
    _Request Body_:\
    `subject_id: ObjectID`

* **POST** `/update` → Update a Subject object with a new Course\
    _Request Body_:\
    `subject_id: ObjectID`\
    `course_id: ObjectID`

* **POST** `/course` → Create a new Course object\
    _Request Body_:\
    `course_id: ObjectID`\
    `name: String`

* **POST** `/course/update` → Update a Course object with a new User (tutor)\
    _Request Body_:\
    `course_id: ObjectID`\
    `tutor_id: ObjectID`

* **POST** `/tutors` → Get all Users (tutors) from a list of User (tutor) ObjectIDs\
    _Request Body_:\
    `tutor_ids: [ObjectID]`

* **POST** `/appointment` → Create a new Appointment object\
    _Request Body_:\
    `appt_id: ObjectID`\
    `course_id: ObjectID`\
    `date: Date`\
    `start_time: Integer`\
    `end_time: Integer`\
    `location: String`\
    `tutor_id: ObjectID`\
    `client_id: ObjectID`\
    `price: Integer`\
    `notes: String`

### **/tutor-operations**
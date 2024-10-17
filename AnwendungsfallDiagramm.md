![Bildschirmfoto vom 2024-10-17 04-49-55](https://github.com/user-attachments/assets/bec73c4c-7756-4ddc-9ad4-cc25b093c5b9)

## Actors :

* **Learner**: Represents the user learning to read.
* **Admin**: Represents the system administrator who manages content.
* **Guest**: Represents a non-connected user who can only consult texts without any in-depth interaction.
* **Database (DB)**: Represents the database where texts, quizzes and user progress are stored.
* **REST API**: Represents the REST API that can be used to interact with the CMS remotely (by third-party services).

## Additional use cases :

* **Register**: The use case for registering a new user.
* **Login**: The use case for logging into the system.
* **Read Text**: Read texts proposed by the CMS.
* **Take Quiz**: Complete a quiz to assess reading comprehension.
* **View Progress**: View reading and quiz progress.
* **Browse Texts**: Allows unregistered (or registered) users to browse available texts.
* **Add Text, Edit Text, Delete Text**: These functions are reserved for the administrator to manage texts.
* **Manage Quiz**: Add or modify quizzes associated with texts.
* **Store Data**: Store data in the database (e.g. when registering, taking a quiz or adding a text).
* **Retrieve Data**: Retrieve data from the database (example: when reading a text or viewing progress).
* **Call API**: A use case to represent interaction with the REST API. This allows third-party applications to connect to the CMS to add, retrieve or delete data.

## Additional relationships:

Use cases such as Register, Login, Read Text, etc., now interact with the database via Store Data or Retrieve Data.
The REST API also enables data to be stored and retrieved, often remotely.
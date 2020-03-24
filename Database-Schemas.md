The isle-server program uses [mongoDB][mongo-db] as its database. As a noSQL document store, [mongoDB][mongo-db] allows data in the database to have a flexible schema. The ISLE server interacts with the database through the [mongoose][mongoose] library, which does provide a schema-based model for the application data.

As of February 2020, the isle-server program has the following tables:

## User

- _email_: user email address (has to be **unique**)
- _name_: name of user
- _password_: user password (at least **six** characters)
- _organization_: organization user belongs to (by default inferred from email address)
- _ownedNamespaces_: [namespaces](#namespace) the user is an owner of
- _enrolledNamespaces_: [namespaces](#namespace) the user is enrolled in as a student
- _picture_: path to the user's profile picture (can be uploaded on profile page of the isle-dashboard)
- _writeAccess_: boolean controlling whether the user can create new courses (default: `false`)
- _administrator_: boolean indicating whether the user is an administrator (default: `false` aside from first registered user)
- _score_: user's accumulated score
- _spentTime_: time user has spent on ISLE
- _lessonData_: [lesson](#lesson)-specific user data (e.g., progress & time spent per lesson)
- _badges_: an array of the badges the user has acquired 
- _anonEmail_: automatically generated random email address used to anonymize user 
- _anonName_: automatically generated random full name used to anonymize user 
- _createdAt_: date the user registered
- _updatedAt_: date the user's data was last updated

## Namespace

- _owners_: array of [users](#user) who are course owners 
- _title_: name of the namespace (has to be **unique**, be at least three characters long and not contain any spaces)
- _description_: description of namespace (at least three characters long)
- _announcements_: array of [announcements](#announcement) for the namespace
- _createdAt_: date the namespace was created
- _updatedAt_: date the namespace was last updated

## Cohort

- _title_: name of the cohort (has to be **unique**)
- _namespace_: [namespace](#namespace) of the cohort
- _members_: array of [users](#user) enrolled in the cohort
- _startDate_: start date for the cohort (by default current date)
- _endDate_: end date for the cohort
- _private_: Boolean controlling whether users should be able to self-register for the cohort
- _emailFilter_: regular expression string restricting which users can view and register for the cohort

## Lesson

- _namespace_: [namespace](#namespace) the lesson belongs to
- _title_: name of the lesson (has to be **unique** for the given namespace and can only consist of lowercase characters without spaces)
- _description_: lesson description
- _active_: Boolean controlling whether lesson can be accessed by users and is visible in the dashboard for users enrolled in the [namespace](#namespace)
- _public_: Boolean controlling whether lesson should be visible in the gallery for other [users](#user) with `writeAccess` (instructors etc.)
- _metadata_: object holding lesson metadata
- _createdAt_: date the lesson was created
- _updatedAt_: date the lesson was last updated

## File

- _title_: original file name
- _filename_: filename with [namespace](#namespace) / [lesson](#lesson) or digit sequence prepended
- _path_: full file path
- _size_: file size in megabyte
- _namespace_: [namespace](#namespace) to which the file was uploaded
- _lesson_: [lesson](#lesson) for which the file was uploaded (if applicable)
- _type_: file type 
- _user_: [user](#user) who uploaded the file
- _owner_: Boolean signaling whether the file was uploaded by a [namespace](#namespace) owner
- _createdAt_: date the file was uploaded
- _updatedAt_: date the file was last updated

## Announcement

- _title_: name of announcement
- _body_: announcement text
- _author_: name of announcement author 
- _email_: email of announcement author
- _picture_: path to profile picture of announcement author
- _createdAt_: date the announcement was created

## SessionData

- _user_: [user](#user) to which the session action belongs
- _lesson_: [lesson](#lesson) during which session action was collected
- _type_: type of recorded action
- _data_: object holding action data

[mongo-db]: https://www.mongodb.com/
[mongoose]: https://mongoosejs.com/
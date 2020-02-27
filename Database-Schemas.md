The isle-server program uses [mongoDB][mongo-db] as its database. As a noSQL document store, [mongoDB][mongo-db] allows data in the database to have a flexible schema. The ISLE server interacts with the database through the [mongoose][mongoose] library, which does provide a schema-based model for the application data.

As of February 2020, the isle-server program has the following tables:

## User

- email: user email address (has to be **unique**)
- name: name of user
- password: user password (at least **six** characters)
- organization: organization user belongs to (by default inferred from email address)
- ownedNamespaces: [namespaces](#namespace) the user is an owner of
- enrolledNamespaces: [namespaces](#namespace) the user is enrolled in as a student
- picture: path to the user's profile picture (can be uploaded on profile page of the isle-dashboard)
- writeAccess: boolean controlling whether the user can create new courses (default: `false`)
- score: user's accumulated score
- spentTime: time user has spent on ISLE
- lessonData: [lesson](#lesson)-specific user data (e.g., progress & time spent per lesson)
- badges: an array of the badges the user has acquired 
- anonEmail: automatically generated random email address used to anonymize user 
- anonName: automatically generated random full name used to anonymize user 

## Namespace

## Cohort

## Lesson

## File

## Announcement

## Session

## SessionData


[mongo-db]: https://www.mongodb.com/
[mongoose]: https://mongoosejs.com/
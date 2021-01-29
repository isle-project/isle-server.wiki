The isle-server program uses [mongoDB][mongo-db] as its database. As a noSQL document store, [mongoDB][mongo-db] allows data in the database to have a flexible schema. The ISLE server interacts with the database through the [mongoose][mongoose] library, which does provide a schema-based model for the application data.

As of February 2021, the isle-server program has the following tables:

## User

- _email_: user email address (has to be **unique**)
- _verifiedEmail_: Boolean indicating whether user has completed the email verification process through clicking on link in registration email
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
- _lessonData_: object with keys being lesson identifiers holding [lesson](#lesson)-specific user data (e.g., progress & time spent per lesson);
- _lessonGrades_: object with keys being [lesson IDs](#lesson), each of which points to an object of key-value pairs, with the keys being IDs of questions in the respective lessons and the values corresponding to the awarded points for said questions
- _lessonGradeMessages_: object with keys being [lesson IDs](#lesson), each of which points to an object of key-value pairs, with the keys being IDs of questions in the respective lessons and the values corresponding to an array of message objects
- _badges_: an array of the badges the user has acquired 
- _anonEmail_: automatically generated random email address used to anonymize user 
- _anonName_: automatically generated random full name used to anonymize user 
- _customFields_: object with keys corresponding to the [CustomUserFields](#CustomUserField) and their values (if assigned to the respective user) 
- _twoFactorAuth_: Boolean indicating whether two-factor authentication is enabled
- _twoFactorAuthSecret_: Base-32 encoded user-specific secret used for enabling two-factor authentication
- _createdAt_: date the user registered
- _updatedAt_: date the user's data was last updated

## Namespace

- _owners_: array of [users](#user) who are course owners 
- _title_: name of the namespace (has to be **unique**, be at least three characters long and not contain any spaces)
- _description_: description of namespace (at least three characters long)
- _lessons_: array of [lesson ids](#lesson) belonging to the namespace
- _announcements_: array of [announcements](#announcement) for the namespace
- _enableTicketing_: Boolean indicating whether the ticketing system should be enabled for the respective namespace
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
- _lockUntil_: `Event` encoding at which time the lesson should be unlocked, i.e. be set from inactive to active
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

## Event

- _time_: time when event should occur (in milliseconds since the epoch)
- _type_: event type 
- _data_: object with the relevant event data
- _done_: Boolean indicating whether event has been processed
- _user_: [user](#user) who created the event

## Ticket

- _title_: ticket title
- _description_: description of the problem
- _component_: name of component for which the problem occurs (defaulting to `General`)
- _namespace_: [namespace](#namespace) for which the lesson was filed
- _lesson_: [lesson](#lesson) on which problem occurred (can be empty)
- _user_: [user](#user) who filed the ticket
- _platform_: object with platform information (web browser, operating system) of user who filed the ticket
- _done_: Boolean indicating whether the ticket has been closed
- _priority_: one of `Low`, `Middle`, or `High` to designate the urgency with which the ticket has to be addressed
- _messages_: array of [ticket messages](#TicketMessage) 
- _attachments_: array of [files](#file) attached to the ticket
- _createdAt_: date the ticket was created
- _updatedAt_: date the ticket was last updated

## TicketMessage

- _body_: message body
- _author_: name of user who sent the message
- _email_: email of user who sent the message
- _picture_: picture of user who sent the message
- _attachments_: array of [files](#file) attached to the message

## CustomUserField

- _name_: name of custom field for [users](#user) 
- _description_: description of custom field for [users](#user) 
- _type_: field type (can be one of `text` for free text, `checkbox` for a Boolean, or `dropdown` for a list of `options`)
- _position_: non-negative integer giving the position of the field in the list of custom fields
- _options_: an array of `options` (only applicable when `type` is set to `dropdown`)
- _userRelation_: optional field indicating whether custom field has a one to `one` or one to `many` relation to the user table, i.e. whether a value of the field is unique to one user or not
- _showOnProfile_: Boolean indicating whether the custom field is displayed on a user's profile page
- _editableOnSignup_: Boolean indicating whether users should be prompted to enter a value for the custom field when signing up
- _editableOnProfile_: Boolean indicating whether the custom field can be edited by users on their profile page

## Backup

- _filename_: name of backup *.zip file (format: `backup\_\<mo\>\_\<day\>\_\<year\>\_\<timestamp\>.zip)
- _path_: full absolute file path
- _size_: size of file (in bytes)
- _createdAt_: date the backup was created
- _updatedAt_: date the backup was last updated

## SketchpadOwnerData

- _lesson_: [lesson](#lesson) of the sketchpad to which the sketchpad data belong
- _id_: identifier of sketchpad in lesson to which the data belong
- _data_: object containing sketchpad annotations from all course owners
- _createdAt_: date sketchpad data object belonging to course owners was created
- _updatedAt_: date sketchpad data object belonging to course owners was last updated

## SketchpadUserData

- _user_: [user](#user) to whom the sketchpad annotations belong
- _lesson_: [lesson](#lesson) of the sketchpad to which the sketchpad data belong
- _id_: identifier of sketchpad in lesson to which the data belong
- _data_: object containing sketchpad annotations from the respective student
- _createdAt_: date sketchpad data object belonging to student was created
- _updatedAt_: date sketchpad data object belonging to student was last updated

## StickyNote

- _title_: title of the note
- _body_: text content of the note
- _left_: number between 0-1 giving the left position of the note
- _top_: number between 0-1 giving the top position of the note
- _user_: [user](#user) who created the note
- _lesson_: [lesson](#lesson) for which the note was created
- _visibility_: one of `private`, `public`, or `instructor` indicating who can view the note
- _createdAt_: date sticky note was created
- _updatedAt_: date sticky note was last updated

## TextEditorDocument

- _id_: identifier of text editor the document belongs to
- _namespace_: [namespace](#namespace) of the lesson with the text editor the document belongs to
- _lesson_: [lesson](#lesson) with the text editor the document belongs to
- _users_: array of [users](#user) who have worked on the document
- _version_: numeric document version
- _doc_: document JSON structure
- _comments_: array of comments left on the document
- _steps_: array of compressed steps constituting the document's history
- _createdAt_: date text document was created
- _updatedAt_: date text document was last updated

## OverviewStatistics

- _nUsers_: number of registered [users](#user) at time when statistics were calculated
- _nInstructors_: number of instructors at time when statistics were calculated
- _nLessons_: number of [lessons](#lesson) at time when statistics were calculated
- _nCohorts_: number of [cohorts](#cohort) at time when statistics were calculated
- _nNamespaces_: number of [namespaces](#namespace) at time when statistics were calculated
- _nSessionData_: number of [sessiondata](#sessiondata) at time when statistics were calculated
- _nEvents_: number of [events](#event) at time when statistics were calculated
- _nFiles_: number of [files](#file) at time when statistics were calculated
- _nInstructors_: number of instructors (users with `writeAccess`) at time when statistics were calculated
- _nTickets_: number of [tickets](#ticket) at time when statistics were calculated
- _nOpenTickets_: number of open [tickets](#ticket) at time when statistics were calculated
- _nClosedTickets_: number of closed [tickets](#ticket) at time when statistics were calculated
- _spentTime_: cumulative time all registered [users](#user) spent on ISLE until time when statistics were calculated
- _dailyActiveUsers_: number of registered [users](#user) who signed in during the last 24 hours
- _weeklyActiveUsers_: number of registered [users](#user) who signed in during the last 7 days
- _monthlyActiveUsers_: number of registered [users](#user) who signed in during the last 30 days
- _actionTypes_: key-value pairs where the keys represent the available [action types][action-types] and the values are the corresponding counts of how many of the respective actions are currently stored in the [sessiondata](#sessiondata) table  
- _createdAt_: date overview statistics were calculated
- _updatedAt_: date overview statistics object was last changed

[mongo-db]: https://www.mongodb.com/
[mongoose]: https://mongoosejs.com/
[action-types]: https://github.com/isle-project/isle-editor/blob/master/%40isle-project/constants/actions.js
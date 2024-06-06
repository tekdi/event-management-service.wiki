### Problem Statement
For managing online and offline events, we created an event management.

### Approach
We will design and implement a database schema to store information about events and their attendees. This schema will include tables for Event and EventAttendees. The database design will be optimized for efficient querying and management of event-related data.

### Solution
* Event Table : The Event table stores detailed information about each event, including its name, description, location, and timing etc.
* EventAttendees Table : The EventAttendees table records information about individuals attending each event, including their names, email addresses etc.

### Database Schema Design
Event Table

| Column Name           | Data Type                   | Description                                                   |
|-----------------------|-----------------------------|---------------------------------------------------------------|
| eventID               | uuid                        | Primary key                               |
| title                 | character varying           | Title of the event                                            |
| shortDescription      | character varying           | Short description of the event                                |
| eventType             | character varying           | Type of the event                                             |
| isRestricted          | boolean                     | Indicates if the event is restricted (default: false)         |
| location              | character varying           | Location of the event                                         |
| longitude             | double precision            | Longitude of the event location                               |
| latitude              | double precision            | Latitude of the event location                                |
| onlineProvider        | character varying           | Online provider for the event                                 |
| maxAttendees          | integer                     | Maximum number of attendees (default: 0)                      |
| recordings            | json                        | Recordings related to the event                               |
| status                | character varying           | Status of the event                                           |
| description           | character varying           | Detailed description of the event                             |
| image                 | character varying           | Image associated with the event                               |
| startDatetime         | timestamp without time zone | Start date and time of the event                              |
| endDatetime           | timestamp without time zone | End date and time of the event                                |
| registrationDeadline  | timestamp without time zone | Registration deadline for the event                           |
| params                | json                        | Additional parameters related to the event                    |
| createdBy             | character varying           | User who created the event                                    |
| updatedBy             | character varying           | User who last updated the event                               |
| createdAt             | timestamp without time zone | Timestamp when the event was created (default: now())         |
| updatedAt             | timestamp without time zone | Timestamp when the event was last updated (default: now())    |
| autoEnroll            | boolean                     | Indicates if auto-enrollment is enabled for the event (default: false) |
| meetingDetails        | jsonb                       | Details about the meeting in JSONB format                     |
| isMeetingNew          | boolean                     | Indicates if the meeting is new                               |

EventAttendees 
| Column Name           | Data Type                   | Description                                                   |
|-----------------------|-----------------------------|---------------------------------------------------------------|
| eventAttendeesId      | uuid                        | Primary key                                                   |
| userId                | uuid                        | Foreign key referencing the user table                               |
| eventId               | uuid                        | Foreign key referencing the event table                               |
| isAttended            | boolean                     | Indicates if the attendee attended the event                  |
| joinedLeftHistory     | jsonb                       | JSONB object containing join/leave history of the attendee    |
| duration              | integer                     | Duration the attendee spent in the event (default: 0)         |
| status                | character varying           | Status of the attendee's enrollment                           |
| enrolledAt            | timestamp without time zone | Timestamp when the attendee enrolled (default: now())         |
| enrolledBy            | uuid                        | ID of the user who enrolled the attendee      |
| updatedAt             | timestamp without time zone | Timestamp when the record was last updated (default: now())   |
| updatedBy             | uuid                        | ID of the user who last updated the record    |



![Event_management](https://github.com/tekdi/event-management-service/assets/126868748/f9bcd485-44f8-46fc-b865-ad85bd5635c0)


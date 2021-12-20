# Events list

We will list all the events used in the Roster system and briefly explain what change do they represent and how are they handled.

## Application form events

### ApplicationFormSubmitted

Fired on: submission of an application by a new applicant.

Consequences: send a confirmation e-mail to the applicant.

### ApplicationFormAccepted

Fired on: applicant's application has been accepted by an interviewer.

Consequences:
* create new member
* start recruitment window (2 months long)
* start mod and bootcamp assessment window (2 weeks long)
* new member promoted to recruit rank

### ApplicationFormRejected

Fired on: applicant's application has been rejected by an interviewer.

Consequences: send rejection e-mail.
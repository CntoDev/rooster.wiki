# Events list

We will list all the events used in the Roster system and briefly explain what change do they represent and how are they handled.

## Application form events

Fired by: `ApplicationForm` class.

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

## Member events

Fired by: `Member` class.

### MemberCreated

Fired on: member acceptance.

Consequences:
* start a recruitment process (saga)
* send a confirmation e-mail to new member

### RecruitTrialExpired

Fired on: 2 months after member acceptance (scheduled).

Consequences:
* discharge recruit if automatic discharge is on and recruit failed to complete the recruitment requirements
* do nothing if manual discharge is on

### RecruitAssessmentExpired

Fired on: 2 weeks after member acceptance (scheduled).

Consequences:
* discharge recruit if mod assessment and bootcamp not completed

### EmailChallenged

Fired on: verification e-mail sent to new member.

Consequences: none

### MemberEmailVerified

Fired on: member has verified it's e-mail used in application form.

Consequences: none

### MemberRejoined

Fired on: a previous member has rejoined the group.

Consequences:
* if member was _alumni_ - skip the recruitment process
* if member was not _alumni_ - start a recruitment window

### AutomaticDischargeToggled

Fired on: interviewer toggled discharge mode for given recruit.

Consequences:
* if manual discharge, recruit cannot be discharged immediately
* if automatic discharge, recruit is discharged on recruitment expiration date if recruitment requirements are not met

### MemberPromoted

Fired on: member has been promoted/demoted to a new rank.

Consequences: none

### ModsChecked

Fired on: interviewer checked mods for given recruit successfully.

Consequences: mod check date written in recruitment record

### BootcampCompleted

Fired on: interviewer completed bootcamp with given recruit successfully.

Consequences: bootcamp completion date written in recruitment record

### EnoughEventsAttended

Fired on: recruit has attended enough events to be eligible for acceptance.

Consequences: fact recorded in recruitment record

### MemberDischarged

Fired on: member has been discharged through any _discharge path_ (recruitment failed, self discharge, lack of activity, breach of regulations).

Consequences: none

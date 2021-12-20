# Events list

We will list all the events used in the Roster system and briefly explain what change do they represent and how are they handled.

## Application form events

Fired by: `ApplicationForm` class.

### ApplicationFormSubmitted

Fired on: submission of an application by a new applicant.

### ApplicationFormAccepted

Fired on: applicant's application has been accepted by an interviewer.

### ApplicationFormRejected

Fired on: applicant's application has been rejected by an interviewer.

## Member events

Fired by: `Member` class.

### MemberCreated

Fired on: member acceptance.

### RecruitTrialExpired

Fired on: recruit trial has expired 2 months after member acceptance (scheduled).

### RecruitAssessmentExpired

Fired on: recruit assessment window has expired 2 weeks after member acceptance (scheduled).

### EmailChallenged

Fired on: verification e-mail sent to new member.

### MemberEmailVerified

Fired on: member has verified it's e-mail used in application form.

### MemberRejoined

Fired on: a previous member has rejoined the group.

### AutomaticDischargeToggled

Fired on: interviewer toggled discharge mode for given recruit.

### MemberPromoted

Fired on: member has been promoted/demoted to a new rank.

### ModsChecked

Fired on: interviewer checked mods for given recruit successfully.

### BootcampCompleted

Fired on: interviewer completed bootcamp with given recruit successfully.

### EnoughEventsAttended

Fired on: recruit has attended enough events to be eligible for acceptance.

### MemberDischarged

Fired on: member has been discharged through any _discharge path_ (recruitment failed, self discharge, lack of activity, breach of regulations).
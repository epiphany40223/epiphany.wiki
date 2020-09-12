# Random thoughts about Google Calendar issues

1. It looks like the JSON of a calendar event is different between these two cases:
    * A resource (calendar) is _invited_ to an event
    * An event is directly placed on the calendar
    * I think we need to handle both of these cases (even though the second one shouldn't happen...?)
1. What happens when you issue an update to an event (for which our resource is an invitee)?
1. Is it possible that someone else can update an event (for which our resource is an invitee) if they are not the owner?
1. If we are going to accept invitations, we also have to check for conflicts
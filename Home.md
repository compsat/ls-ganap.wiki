## The Project

LS Ganap is an event tracking system for the Loyola Schools of the Ateneo de Manila University developed by the Computer Society of the Ateneo (CompSAt).

## Functionality

**Entities**

_Entities pertain to offices and organizations within the Loyola Schools. Offices will have a name, department, description, and a list of subscribers. Orgs will have a name, cluster, description, and a list of subscribers._

* _Creating_ of entity accounts by an admin account
* _Reading_ of entity account pages for all users
  * Entities can be subscribed to by users, notifying them of entity account activity
* _Updating_ of entity account details by admin account or the same entity account
* _Deleting_ of entity accounts by an admin account or by the same entity account

**Events**

_Events pertain to events posted and hosted by entities. Events will have a name, list of date–times, venue, description, promo, tags, and a list of subscribers. They will be associated with the entities that post them._

* _Creating_ of events by entity accounts (offices and orgs)
  * Actual posting of events will be done on approval by an admin account for orgs; office events will be posted automatically
* _Reading_ of events for all users
  * Events can be grouped and viewed by date–time, entity, and tags
  * Events can be subscribed to by users, notifying them of event activity
* _Updating_ of events by entity accounts
* _Deleting_ of events by entity accounts
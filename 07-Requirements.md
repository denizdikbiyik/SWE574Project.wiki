## Admin Dashboard (Alper)
- history (register, create, edit, delete, apply, confirm, delivered ??)
- filter history with time filter
- graph the history
- how many service given, taken ..
- login control of the users (how many online ??)
- showcase (öne çıkarma)
- make service inactive (flagleme)
- make user inactive (flagleme)

The admin shall be able to monitor the past activities of the members in the system for a chosen period via a admin control panel (or a dashboard?).
The admin shall be able to filter and monitor the service offers created by the members and the details of these offers in a chosen period.
The details of the offers shall include all the information provided by the creator of the offer, the editing history of the offer and the number of requests for the offer.
The admin shall be able to see the number of the service offers created by the members in a chosen period.
The admin shall be able to see the status of the service offers created by the members in a chosen period.
The status of the service offer shall include “received request”, “no request”, “request accepted”, “no accepted request”, “cancelled before delivery”, “accepted request cancelled”, “offer with no requests cancelled”, “offer with requests cancelled”, “offers with accepted requests cancelled”, “services delivered”, “service with accepted request not delivered”, “delivery deadline passed without delivery” labels.
The admin shall be able to filter and monitor the requests created for the services available in the system and the details of these requests in a chosen period.
The admin shall be able to see the number of requests created by the members in a chosen period.
The admin shall be able to filter and monitor the services delivered and the details of these services in a chosen period.
The admin shall be able to see the number of services delivered in a chosen period.
The admin shall be able to filter and monitor the service offers cancelled and the details of these offers in a chosen period.
The admin shall be able to see the number of service offers cancelled in a chosen period.
The admin shall be able to filter and monitor the events created by the members and the details of these events in a chosen period.
The admin shall be able to filter and monitor the members accepting the events in a chosen period.
The admin shall be able to filter and monitor the highest rated users and services delivered in a chosen period via the control panel.
The admin shall be able to monitor the user profiles and their activity history via the control panel.
The admin shall be able to monitor the new registrations and their number for a chosen period via the control panel.
The admin shall be able to monitor the online members and their number via the control panel.
The admin shall be to choose a service to showcase as a “featured service” from the available services offered via the control panel.
The admin shall be able to display the “featured service” to visitors (?) and members in the main page.
The system will display the featured service for a duration of one week.
The admin should be able to see and be notified of the complaints of abuse and misconduct reported by the members by email (?) and via the control panel.
The admin should be able to inactivate any member.
The admin should be able to inactivate/cancel any service offer.
The admin should be able to inactivate/cancel any request for an offer.
The admin should be able to inactivate any event.



## Recommendation (Deniz)
- followed göre öneri
- behavior based - history göre
- for new comers track from profile (friend activity ile de)
- recommendation rating + önerilenlere başvuruyorsa ok

Users will be able to get recommendations according to their applied services.
Users will be able to get recommendations according to their followed friends.
Users will be able to get recommendations according to their recommendation rating.
Users will be able to get recommendations according to their profile information if they are new comers.



## Effective Search (Sultan)
- search interested
- search by locationa göre distance (yer seçip ona göre)
- search by delivery time
- by text
- add these search to the event too

Users will be able to search according to their interests.
Users will be able to search by location.
Users will be able to search according to the location they choose.
Users will be able to search by determining the distance according to their location.
Users will be able to search by determining the distance according to the location they choose.
Users will be able to search other users.
Users will be able to search by any word.
Users will be able to search for events by any date they choose.



## History (Sultan)
- what I offered
- what I took

Users will be able to see their past activities
Users will be able to see past activities of other users.
Users will be able to see users who have participated in other users' past activities.
Users will be able to see past events they have attended.



## Deadline (Alper)
- application (decide that) - (will be selected while creating by owner)
- edit (+ delete ?) (24 hour)

The offer creator shall be able to determine a deadline for requests to be sent to that offer.
The system shall delete the service offer if there’s no request for that offer until the deadline.
The offer creator shall be able to edit the offer only two times at most.
The offer creator shall be able to edit the offer only before 24 hours left to the application deadline (or delivery time?).
The offer creator shall be able to accept any request only before 24 hours left to delivery time (?).
The system shall delete any service offer from display when the delivery date expires.




## Communication (Emre)
- between service provider and taker as forum
- between event provider taker as forum

Service providers and approved candidates should be able to communicate with each other in a private chat. 
Event providers and participants should be able to communicate with each other in a general chat.
Chat should be disabled for service providers and candidates if candidate is not approved or service date is passed 1 day.
Chat should be disabled for event organizers and participants if participant is not approved or event date is passed 1 day.
Any user should be able to block another user from private chatting.
Any user should be able to unblock another user from private chatting.

Kullanıcı 1 kere hizmet aldıktan sonra sohbet açık kalmalı mı?






## Notification (bende var ama tam neler olacak onlara göre geliştirelim) (Deniz)

Users will be able to get notification when an application is done to their service.
Users will be able to get notification when their service application is accepted.
Users will be able to get notification when a service they applied is edited.
Users will be able to get notification when a service they applied is deleted.
Users will be able to get notification when a request is done from them.
Users will be able to get notification when a service is created with their request.
Users will be able to get notification when an application is done to their event.
Users will be able to get notification when their event application is accepted.
Users will be able to get notification when an event they applied is edited.
Users will be able to get notification when an event they applied is deleted.
Users will see unread messages on the navigation if they have unread notifications.
Users will be able to make notifications read when they open the notification.
Users will not be able to open the notification for deleted object.
Users will be able to make notifications read for deleted objects when they open the notification page.



## Followed Page (w3c activity stream) (Muhammed)
- followed users' recent activities (create, edit, delete, apply, confirm ??)

Users shall see a feed that shows the activities of the users they follow.
The feed shall show the services created by the users that are followed.
The feed shall show the services applied by the users that are followed.
The feed shall show the services taken by the users that are followed.
The feed shall show the services updated by the users that are followed.
The feed shall show the comments written to any service by the users that are followed.
The feed shall show the events created by the users that are followed.
The feed shall show the events applied by the users that are followed.
The feed shall show the events taken by the users that are followed.
The feed shall show the events updated by the users that are followed.
The feed shall show the comments written to any event by the users that are followed.
The feed shall show the items in the order of activity creation time from newest to the oldest.





## Roles (Muhammed)
- admin and user types

Users may have a role called Admin User.
Admin Users shall be able to operate like regular users.
Admin Users shall be able to reach the admin dashboard.





## Main Page (Emre)
- at first, most important
- show featured (showcase) services
- show nonusers too

Main page should show showcased services suiting to a set of predetermined criteria for current user’s profile.
Main page should show services provided by users that are followed by current user.
Main page should show showcased events suiting to a set of predetermined criteria for current user’s profile.
Main page should show events organized by users that are followed by current user.
Anonymous users should see showcased services in close to their location if location information is available in the main page.
Anonymous users should see showcased services generally if location information is not available in the main page.
Anonymous users should see showcased events in close to their location if location information is available in the main page.
Anonymous users should see showcased events generally if location information is not available in the main page.





# MORE

*** API

3 milestone (2 for development)
- more milestones but 3 of them with customer
1st > after 4 weeks

TODO:
* requirement
* usecase diagram
* milestone çatı (ilki 4 haftaya çatı koy ve dallandır)
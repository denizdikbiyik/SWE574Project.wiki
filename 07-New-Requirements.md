## Admin Dashboard (Alper)
- history (register, create, edit, delete, apply, confirm, delivered ??)
- filter history with time filter
- graph the history
- how many service given, taken ..
- login control of the users (how many online ??)
- showcase (öne çıkarma)
- make service inactive (flagleme)
- make user inactive (flagleme)

The user with admin role shall be able to monitor the past activities of the members in the system for a chosen period via an admin dashboard.
The user with admin role shall be able to filter and monitor the services created by the members. 
The user with admin role shall be able to see the details of the services in a chosen period.
The details of the services shall include all the information provided by the creator of the service, the editing history of the service and the number of applications for the service.
The user with admin role shall be able to see the number of the services created by the members in a chosen period.
The user with admin role shall be able to see the status of the services created by the members in a chosen period.





The status of the service shall include “received application”, “no application”, “application accepted”, “no accepted application”, “cancelled before delivery”, “accepted request cancelled”, “offer with no requests cancelled”, “offer with requests cancelled”, “offers with accepted requests cancelled”, “services delivered”, “service with accepted request not delivered”, “delivery deadline passed without delivery” labels.
The user with admin role shall be able to filter and monitor the requests created for the services available in the system and the details of these requests in a chosen period.
The user with admin role shall be able to see the number of requests created by the members in a chosen period.
The user with admin role shall be able to filter and monitor the services delivered and the details of these services in a chosen period.
The user with admin role shall be able to see the number of services delivered in a chosen period.
The user with admin role shall be able to filter and monitor the service offers cancelled and the details of these offers in a chosen period.
The user with admin role shall be able to see the number of service offers cancelled in a chosen period.
The user with admin role shall be able to filter and monitor the events created by the members and the details of these events in a chosen period.
The user with admin role shall be able to filter and monitor the members accepting the events in a chosen period.
The user with admin role shall be able to filter and monitor the highest rated users and services delivered in a chosen period via the control panel.
The user with admin role shall be able to monitor the user profiles and their activity history via the control panel.
The user with admin role shall be able to monitor the new registrations and their number for a chosen period via the control panel.
The user with admin role shall be able to monitor the online members and their number via the control panel.
The user with admin role shall be to choose a service to showcase as a “featured service” from the available services offered via the control panel.
The user with admin role shall be able to display the “featured service” to visitors (?) and members in the main page.
The system will display the featured service for a duration of one week.
The user with admin role should be able to see the complaints of abuse and misconduct reported by the members on the dashboard.
The user with admin role should be able to inactivate any member.
The user with admin role should be able to inactivate/cancel any service offer.
The user with admin role should be able to inactivate/cancel any request for an offer.
The user with admin role should be able to inactivate any event.



## Recommendation (Deniz)
- followed göre öneri
- behavior based - history göre
- for new comers track from profile (friend activity ile de)
- recommendation rating + önerilenlere başvuruyorsa ok

Users will be able to get recommendations according to their applied services.
Users will be able to get recommendations according to their followed friends' activities.
Users will be able to get recommendations according to their recommendation rating.
Users will be able to get recommendations according to their profile information if they are new comers.
Usera shall be able to rate their recommendations.



## Effective Search (Sultan)
- search interested
- search by locationa göre distance (yer seçip ona göre)
- search by delivery time
- by text
- add these search to the event too

Users will be able to search services according to tags.
Users will be able to search services by location on their profile.
Users will be able to search services according to the location they choose.
Users will be able to search services by determining the distance according to the location on their location.
Users will be able to search services by determining the distance according to the location they choose.
Users will be able to search services by delivery time of the service.
Users will be able to search services by any word on the name and description.
Users will be able to search events according to tags.
Users will be able to search events by location on their profile.
Users will be able to search events according to the location they choose.
Users will be able to search events by determining the distance according to the location on their location.
Users will be able to search events by determining the distance according to the location they choose.
Users will be able to search events by delivery time of the service.
Users will be able to search events by any word on the name and description.




## History (Sultan)
- what I offered
- what I took

Users will be able to see history of their created services.
Users will be able to see history of their applied services.
Users will be able to see history of their created events.
Users will be able to see history of their applied events.
Users will be able to see history of their created requests.
Users will be able to see history of requests wanted from them.



## Deadline (Alper)
- application (decide that) - (will be selected while creating by owner)
- edit (+ delete ?) (24 hour)

The offer creator shall be able to determine a deadline for requests to be sent to that offer.
The system shall delete the service offer if there’s no request for that offer until the deadline.
The offer creator shall be able to edit the offer only two times at most.
The offer creator shall be able to edit the offer only before 24 hours left to the delivery time.
The offer creator shall be able to delete the offer only before 24 hours left to the delivery time.
The offer creator shall be able to accept any request until 24 hours left to delivery time.
The system shall remove any service offer from display when the delivery date expires.




## Communication (Emre) (gizlilik konusu sorulacak)
- between service provider and taker as forum
- between event provider taker as forum

Service providers and takers should be able to communicate with each other under the service.
Event providers and takers should be able to communicate with each other under the service.
Service providers and takers should be able to communicate with each other under the event.
Event providers and takers should be able to communicate with each other under the event.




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
Users will be able to get notification when a comment is added to their own service.
Users will be able to get notification when a comment is added to the service they applied.
Users will be able to get notification when a comment is added to their own event.
Users will be able to get notification when a comment is added to the event they applied.
User with admin role will be able to get notification when a complaint is made.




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

Main page should show featured services.
Main page should list all services.
Main page should list all events.
Users will be able to go to details of the listed services.
Users will be able to go to details of the listed events.
Visitors will not be able to go to details of the listed services.
Visitors will not be able to go to details of the listed events.



# MORE

*** API

3 milestone (2 for development)
- more milestones but 3 of them with customer
1st > after 4 weeks

TODO:
* requirement
* usecase diagram
* milestone çatı (ilki 4 haftaya çatı koy ve dallandır)
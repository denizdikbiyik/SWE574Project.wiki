## Logged Items
* Operations:
> createservice, editservice, deleteservice, createserviceapplication, editserviceapplication, deleteserviceapplication, confirmtaken, confirmgiven, earncredit, spentcredit, createevent, editevent, deleteevent, createeventapplication, deleteeventapplication, editprofile, follow, unfollow, removemyfollower, createrating, editrating, deleterating, addadmin, removeadmin, createservicecommunication, createeventcommunication, deleteservicecommunication, deleteeventcommunication, like, unlike, createcomplaint, editcomplaint, deletecomplaint, deactivate, activate, deactivateserviceapplication, deactivateeventapplication
* Item types:
> service, event, user
* Affected item types:
> user

## Logging Details
* ServiceCreateView:
> log: operation="createservice", itemType="service", itemId=new_service.pk, userId=request.user
* ServiceDetailView:
> log: operation="createserviceapplication", itemType="service", itemId=service.pk, userId=request.user
* ApplicationDeleteView:
> log: operation="deleteserviceapplication", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=self.request.user
* ApplicationEditView:
> log: operation="editserviceapplication", itemType="service", itemId=application.service.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=self.request.user
* ConfirmServiceTaken:
> log: operation="confirmtaken", itemType="service", itemId=service.pk, userId=request.user
* ConfirmServiceGiven:
> log: operation="confirmgiven", itemType="service", itemId=service.pk, userId=request.user
* CreditExchange:
> log1: operation="earncredit", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=service.creater.pk, userId=service.creater

> log2: operation="spentcredit", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=application.applicant
* ServiceEditView:
> log: operation="editservice", itemType="service", itemId=service.pk, userId=request.user
* ServiceDeleteView:
> log1: operation="deleteserviceapplication", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=request.user

> log2: operation="deleteservice", itemType="service", itemId=service.pk, userId=request.user
* EventCreateView:
> log: operation="createevent", itemType="event", itemId=new_event.pk, userId=request.user
* EventApplicationDeleteView:
> log: operation="deleteeventapplication", itemType="event", itemId=event.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=self.request.user
* EventDetailView:
> log: operation="createeventapplication", itemType="event", itemId=event.pk, userId=request.user
* EventEditView:
> log: operation="editevent", itemType="event", itemId=event.pk, userId=request.user
* EventDeleteView:
> log1: operation="deleteeventapplication", itemType="event", itemId=event.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=request.user

> log2: operation="deleteevent", itemType="event", itemId=event.pk, userId=request.user
* ProfileEditView:
> log: operation="editprofile", itemType="user", itemId=pk, userId=request.user
* AddFollower:
> log: operation="follow", itemType="user", itemId=follow_pk, userId=request.user
* RemoveFollower:
> log: operation="unfollow", itemType="user", itemId=follow_pk, userId=request.user
* RemoveMyFollower:
> log: operation="removemyfollower", itemType="user", itemId=follower_pk, userId=request.user
* RateUser:
> log: operation="createrating", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=new_rating.rated.pk, userId=request.user
* RateUserEdit:
> log: operation="editrating", itemType="service", itemId=rating.service.pk, affectedItemType="user", affectedItemId=rating.rated.pk, userId=request.user
* RateUserDelete:
> log: operation="deleterating", itemType="service", itemId=rating.service.pk, affectedItemType="user", affectedItemId=rating.rated.pk, userId=request.user
* AddAdminView:
> log: operation="addadmin", itemType="user", itemId=pk, userId=request.user
* RemoveAdminView:
> log: operation="removeadmin", itemType="user", itemId=pk, userId=request.user
* ServiceDetailCommunicationView:
> log = operation="createservicecommunication", itemType="service", itemId=service.pk, userId=request.user
* EventDetailCommunicationView:
> log = operation="createeventcommunication", itemType="event", itemId=event.pk, userId=request.user
* ServiceCommunicationDeleteView:
> log = operation="deleteservicecommunication", itemType="service", itemId=service.pk, userId=self.request.user
* EventCommunicationDeleteView:
> log = operation="deleteeventcommunication", itemType="event", itemId=event.pk, userId=self.request.user
* ServiceLike:
> log = operation="like", itemType="service", itemId=pk, userId=request.user
* ServiceUnlike:
> log = operation="unlike", itemType="service", itemId=pk, userId=request.user
* EventLike:
> log = operation="like", itemType="event", itemId=pk, userId=request.user
* EventUnlike:
> log = operation="unlike", itemType="event", itemId=pk, userId=request.user
* ComplaintUser:
> log = operation="createcomplaint", itemType="user", itemId=complainted.pk, userId=request.user
* ComplaintUserEdit:
> log = operation="editcomplaint", itemType="user", itemId=complaint.complainted.pk, userId=request.user
* ComplaintUserDelete:
> log = operation="deletecomplaint", itemType="user", itemId=complaint.complainted.pk, userId=request.user
* DeactivateService:
> log = operation="deactivate", itemType="service", itemId=pk, userId=request.user
* DeactivateEvent:
> log = operation="deactivate", itemType="event", itemId=pk, userId=request.user
* DeactivateUser:
> log = operation="deactivate", itemType="service", itemId=service.pk, userId=request.user

> log = operation="deactivate", itemType="event", itemId=event.pk, userId=request.user

> log = operation="deactivate", itemType="user", itemId=pk, userId=request.user
* ActivateUser:
> log = operation="deactivate", itemType="user", itemId=pk, userId=request.user
* DeactivateServiceApplication:
> log = operation="deactivateserviceapplication", itemType="service", itemId=theserviceApplication.service.pk, userId=request.user
* DeactivateEventApplication:
> log = operation="deactivateeventapplication", itemType="event", itemId=theeventApplication.event.pk, userId=request.user
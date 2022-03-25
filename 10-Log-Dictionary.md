## Logging
* ServiceCreateView:
> log = Log.objects.create(operation="createservice", itemType="service", itemId=new_service.pk, userId=request.user)
* ServiceDetailView:
> log = Log.objects.create(operation="createserviceapplication", itemType="service", itemId=service.pk, userId=request.user)
* ApplicationDeleteView:
> log = Log.objects.create(operation="deleteserviceapplication", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=self.request.user)
* ApplicationEditView:
> log = Log.objects.create(operation="editserviceapplication", itemType="service", itemId=application.service.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=self.request.user)
* ConfirmServiceTaken:
> log = Log.objects.create(operation="confirmtaken", itemType="service", itemId=service.pk, userId=request.user)
* ConfirmServiceGiven:
> log = Log.objects.create(operation="confirmgiven", itemType="service", itemId=service.pk, userId=request.user)
* CreditExchange:
> log1 = Log.objects.create(operation="earncredit", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=service.creater.pk, userId=service.creater)

> log2 = Log.objects.create(operation="spentcredit", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=application.applicant)
* ServiceEditView:
> log = Log.objects.create(operation="editservice", itemType="service", itemId=service.pk, userId=request.user)
* ServiceDeleteView:
> log1 = Log.objects.create(operation="deleteserviceapplication", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=request.user)

> log2 = Log.objects.create(operation="deleteservice", itemType="service", itemId=service.pk, userId=request.user)
* EventCreateView:
> log = Log.objects.create(operation="createevent", itemType="event", itemId=new_event.pk, userId=request.user)
* EventApplicationDeleteView:
> log = Log.objects.create(operation="deleteeventapplication", itemType="event", itemId=event.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=self.request.user)
* EventDetailView:
> log = Log.objects.create(operation="createeventapplication", itemType="event", itemId=event.pk, userId=request.user)
* EventEditView:
> log = Log.objects.create(operation="editevent", itemType="event", itemId=event.pk, userId=request.user)
* EventDeleteView:
> log1 = Log.objects.create(operation="deleteeventapplication", itemType="event", itemId=event.pk, affectedItemType="user", affectedItemId=application.applicant.pk, userId=request.user)

> log2 = Log.objects.create(operation="deleteevent", itemType="event", itemId=event.pk, userId=request.user)
* ProfileEditView:
> log = Log.objects.create(operation="editprofile", itemType="user", itemId=pk, userId=request.user)
* AddFollower:
> log = Log.objects.create(operation="follow", itemType="user", itemId=follow_pk, userId=request.user)
* RemoveFollower:
> log = Log.objects.create(operation="unfollow", itemType="user", itemId=follow_pk, userId=request.user)
* RemoveMyFollower:
> log = Log.objects.create(operation="removemyfollower", itemType="user", itemId=follower_pk, userId=request.user)
* RateUser:
> log = Log.objects.create(operation="createrating", itemType="service", itemId=service.pk, affectedItemType="user", affectedItemId=new_rating.rated.pk, userId=request.user)
* RateUserEdit:
> log = Log.objects.create(operation="editrating", itemType="service", itemId=rating.service.pk, affectedItemType="user", affectedItemId=rating.rated.pk, userId=request.user)
* RateUserDelete:
> log = Log.objects.create(operation="deleterating", itemType="service", itemId=rating.service.pk, affectedItemType="user", affectedItemId=rating.rated.pk, userId=request.user)
* AddAdminView:
> log = Log.objects.create(operation="addadmin", itemType="user", itemId=pk, userId=request.user)
* RemoveAdminView:
> log = Log.objects.create(operation="removeadmin", itemType="user", itemId=pk, userId=request.user)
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
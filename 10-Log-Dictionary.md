## Logging
* ServiceCreateView:
* - log = Log.objects.create(operation="createservice", itemType="service", itemId=new_service.pk, userId=request.user)
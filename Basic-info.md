Api key = "643fc18bf655df20be800fbf3c9608e2244d0673c1860b1622611a75b1e1ed2a"
I mentioned it in appsettings.json as well.
Please use localdb connection to update database and start testing my application.
You can also run tests (I used in memory db for this purpose).

* Here is a connection string to the sql db in Azure: Server=tcp:premisecontracts.database.windows.net,1433;Initial Catalog=PremiseContracts;Persist Security Info=False;User ID=user12345;Password=!pc12345;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;

* Here is a link of deployed api service in Azure: https://premisecontractsapi.azurewebsites.net
* Please use Postman to check functionality.
* Add Authorization Type: API Key -> Key:XApiKey, Value:643fc18bf655df20be800fbf3c9608e2244d0673c1860b1622611a75b1e1ed2a, Add to:Header
* Get https://premisecontractsapi.azurewebsites.net/Contracts
* Post https://premisecontractsapi.azurewebsites.net/Contracts with Params -> raw (JSON)
> Body example:
> { 
>   "premiseCode": "ABCDE00001", 
>   "equipmentCode": "EQ00000001", 
>   "quantity": 1 
> }
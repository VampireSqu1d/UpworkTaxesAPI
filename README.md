
This project uses user-secrets for storing and retriving a token for accessing the Banxico API.

Go here to generate you API token: https://www.banxico.org.mx/SieAPIRest/service/v1/token

After having your token you have to run the nexts commands inside of your project folder:
```
dotnet user-secrets init
```

```
dotnet user-secrets set "MyApiSettings:BanxicoToken" "your-actual-api-token-here"
```
After that you should be able to to run the project with the following command:
```
dotnet run 
```


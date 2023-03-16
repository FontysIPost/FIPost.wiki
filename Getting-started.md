## ⚙️ Prerequisite
* Your favourite IDE
* .NET Core 3.1
* Git
* SQL server management studio 19
* Node v14.15.5
* NPM v6.14.11

optional:
* [NVM](https://github.com/coreybutler/nvm-windows/releases) (Node Version Manager)
## ⚒️ Development
Clone the repository:
```sh
git clone --recursive https://github.com/FontysIPost/FIPost.git
```
Navigate to `./ui` folder and install dependencies:
```sh
# Check which node you're using: node -v
# To switch node version: nvm use v14.15.5
npm i
```
Run the frontend UI and open `http://localhost:8080/` when ready:
```sh
npm run serve
```
Create a `MSSQL` Database and navigate to three `appsettings.Development.json` in `./locatie-service`, `./pakketservice` and `./personeel-service` and put your credentials:
```json
{
  "ConnectionString": "Server=;Database=;User Id=;Password=;",
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  }
}
```
Run all the following services, `personeel-service: IIS Express`, `PakketService: IIS Express`, `LocatieService: IIS Express`, `authentication-service: IIS Express` and `api-gateway: IIS Express`

In order to use the functionality in the application, you have to put your login info into your database table Person. Then you can access the dashboard.

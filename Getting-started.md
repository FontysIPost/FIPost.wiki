## ⚙️ Prerequisite
* Your favourite IDE
* .NET 6
* Git
* SQL server management studio 19
* Cisco AnyConnect (Fontys students connecting their MSSQL database)
* Node v14.15.5
* NPM v6.14.11
* Java 11+ (OWASP ZAP security testing program)

optional:
* [NVM](https://github.com/coreybutler/nvm-windows/releases) (Node Version Manager)

## ⚒️ Development
1.  Clone the repository:
```sh
git clone --recursive https://github.com/FontysIPost/FIPost.git
```
2.  Navigate to `./ui` folder and install dependencies:
```sh
# Check which node/npm you're using: `node -v` and/or `npm -v`
# To install and switch node version: 
# nvm install v14.15.5
# nvm use v14.15.5
# To install the correct npm version:
# npm install -g npm@6.14.11
npm i
```
3. Copy `.env.example` and past it as `.env` and populate these ports
```dotenv
VUE_APP_API_GATEWAY=https://Localhost:44311
VUE_APP_URL=Localhost:8080
```
4.  Run the frontend UI and open `http://localhost:8080/` when ready:
```sh
npm run serve
```
5. Create a `MSSQL` Database and navigate to three `appsettings.Development.json` in `./LocationService`, `./pakketservice` and `./EmployeeService` and put your credentials:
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
6. In order to access the application, you have to create your login details into table `Person`. Then you can login after you complete the last step.

7. Run all the following services, `EmployeeService: IIS Express`, `PakketService: IIS Express`, `LocationService: IIS Express`, `authentication-service: IIS Express` and `api-gateway: IIS Express`

## 🪲Security Testing
1. In order to use OWASP ZAP, follow the [install](https://www.zaproxy.org/getting-started/) steps from OWASP. Make sure to have JRE 11+!
2. Open de app and change the port to `8081` in `Tools > Options > Network > Local Servers/Proxies` (default 8080 but vue is already using that)
3. Click the Quick Start tab of the Workspace Window.
4. Click the large Automated Scan button.
5. In the URL to attack text box, enter the full URL of the web application you want to attack.
```
http://localhost:8080/
```
6. Click the Attack

ZAP will proceed to crawl the web application with its spider and passively scan each page it finds. Then ZAP will use the active scanner to attack all of the discovered pages, functionality, and parameters.

### Interpret Your Test Results
As ZAP spiders your web application, it constructs a map of your web applications’ pages and the resources used to render those pages. Then it records the requests and responses sent to each page and creates alerts if there is something potentially wrong with a request or response.

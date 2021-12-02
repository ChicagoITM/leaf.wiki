The official installation instructions for the Leaf application can be found at [https://leafdocs.rit.uw.edu](https://leafdocs.rit.uw.edu).

A video walkthrough of the University of Chicago's installation and deployment process is available at [Box.com](https://uchicago.box.com/s/ukz9y3dmkanpt4ovx6f249pkesa3hel2). See below for a transcribed checklist of the implementation steps. Please be sure to follow [Step 5](https://github.com/ChicagoITM/leaf/wiki/Installation-and-Deployment-Guide/_edit#from-the-leaf-client-application-host-server) of the Leaf Client Application server configuration to ensure that Application Request Routing IIS module is properly installed and configured as **this step isn't covered in the video**.

#### From a workstation or other appropriate machine:
1. Retrieve application source code from GitHub to local path:
   1. If installing a new instance: `git clone https://github.com/ChicagoITM/leaf.git`
   1. If upgrading an existing instance: `git pull https://github.com/ChicagoITM/leaf.git`
1. Customize the attestation confirmation text as needed: `src/ui-client/src/components/Attestation/StandardAttestationConfirmation.tsx`
1. Build and deploy Leaf client application in a command window from the `src/ui-client` folder
   1. Install Leaf client dependencies: `npm install`
   1. Build Leaf client: `npm run build`
   1. Copy Leaf client files in `src/ui-client/build` to web docs folder on Leaf client application host server
1. Build and deploy Leaf API application in a command window from the `src/server` folder:
   1. Build deployment files: `dotnet publish -o "publish" -c Debug -r win-x64 API`
   1. The previous command should have created the Leaf API files in the `src/server/publish` folder.
      1. If installing a new instance: customize the `src/server/publish/appsettings.json` configuration file as needed for your particular instance/institution.
      1. If upgrading an existing instance: compare the existing `appsettings.json` configuration file on the Leaf API application host server with the newly created file `src/server/publish/appsettings.json`, adjusting for any differences as needed.  It's recommended to keep a copy of the server's `appsettings.json` file somewhere as a backup.
   1. Copy the Leaf API files in `src/server/publish` to the web docs folder (or /leafapi application sub-directory) on the Leaf API application host server.  If upgrading an existing instance, take care not to overwrite the existing `appsettings.json` configuration file with the 'vanilla' file in the github repository.
1. If upgrading an existing instance, the Leaf application code has now been updated.  Follow the instructions in the [Leaf Application Database](https://github.com/ChicagoITM/leaf/wiki/Installation-and-Deployment-Guide/#leaf-application-database) section below to update the Leaf application database and complete the upgrade.
1. Create Leaf JWT certificate and key
   1. Download and install OpenSSL; Windows binaries are available at https://slproweb.com/products/Win32OpenSSL.html
   1. Replace 'dev.leaf.tld' in the first command below with something appropriate for your instance such as 'leaf.example.edu', and replace <password> with an appropriate password in the second command.
   1. `openssl req -nodes -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 3650 -subj "/CN=urn:leaf:issuer:dev.leaf.tld"`
   1. `openssl pkcs12 -in cert.pem -inkey key.pem -export -out leaf.pfx -password pass:<password>`
1. Copy the JWT files to a folder on the Leaf API host server outside of the web document path Leaf API application host server

#### From the Leaf client application host server:
1. Open IIS Manager
1. Create a new application pool for the Leaf client application
1. Create a web site for the Leaf client application
1. Add https binding with appropriate SSL certificate
1. Install Application Request Routing module if needed: [https://www.iis.net/downloads/microsoft/application-request-routing](https://www.iis.net/downloads/microsoft/application-request-routing)
   1. After installation, tick the 'Enable proxy' checkbox within the 'Server Proxy Settings...' Action for the module, leaving the remaining values defaulted.
1. Install URL Rewrite module if needed: [https://www.iis.net/downloads/microsoft/url-rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)
1. Add URL Rewrite rule:
   1. Rule Template: `Inbound rules` => `Blank rule`
   1. Requested URL `Matches the Pattern` Using `Regular Expressions`
   1. Pattern `api/(.*)`, `Ignore case`
   1. Action Type `Rewrite`, Rewrite URL `https://leafapi.example.edu/api/{R:1}`, `Append query string`, `Stop processing subsequent rules`

#### From the Leaf API application host server:
1. Open IIS Manager
1. Create a new application pool for the Leaf API application and enable the `Load User Profile` setting, which is needed for proper JWT handling
1. Create a web site for the Leaf API application
1. Add https binding with appropriate SSL certificate
1. Create web application for Leaf API on newly created web site
1. Grant read permissions for the IIS application pool identity to access the local folder where JWT files were copied earlier.  For example right-click folder => Properties => Security => Edit => Add => Change location to local server and search for user `IIS AppPool\<app pool name>`
1. Install the .NET Core Hosting Bundle if needed: [https://dotnet.microsoft.com/download/dotnet](https://dotnet.microsoft.com/download/dotnet)
1. Install URL Rewrite module if needed: [https://www.iis.net/downloads/microsoft/url-rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)
1. Add environment variables to the Leaf API web site under system.webServer/aspNetCore => applicationHost.config
   1. `LEAF_JWT_CERT` => `C:\path\to\cert.pem`
   1. `LEAF_JWT_KEY` => `C:\path\to\key.pfx`
   1. `LEAF_JWT_KEY_PW` => `<password> specified in OpenSSL command above`
   1. `LEAF_APP_DB` => `Data Source=server.domain;Initial Catalog=LeafAppDatabaseName;User Id=uid;Password=password`
   1. `LEAF_CLIN_DB` => `Data Source=server.domain;Initial Catalog=LeafClinicalDatabaseName;User Id=uid;Password=password`
   1. `SERILOG_DIR` => `C:\path\to\logging\folder`
1. Add URL Rewrite rule:
   1. Rule Template: `Inbound rules` => `Blank rule`
   1. Requested URL `Matches the Pattern` Using `Regular Expressions`
   1. Pattern `^(api/.*)`, `Ignore case`
   1. Action Type `Rewrite`, Rewrite URL `leafapi/{R:0}`, `Append query string`

#### Leaf Application Database:
1. For a new installation, execute the SQL scripts in the `src/db/build` folder: `LeafDB.Schema.sql` and `LeadDB.Init.sql`
1. If upgrading an existing instance where the Leaf application database already exists then execute the SQL scripts in the `src/db/migration` folder in order of increasing version number to match the Leaf version installed.
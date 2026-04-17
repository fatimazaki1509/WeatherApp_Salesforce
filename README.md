p
}# WeatherApp Salesforce project

This repository contains a minimal Salesforce DX project scaffold for the WeatherApp integration.

Quick start

1. Install Salesforce CLI: https://developer.salesforce.com/tools/sfdxcli
2. Authorize an org:

```powershell
sfdx auth:web:login -d -a MyDevOrg
```

3. Deploy source to the org:

```powershell
sfdx force:source:deploy -p force-app
```

Replace the placeholder Apex implementation with your weather API integration.

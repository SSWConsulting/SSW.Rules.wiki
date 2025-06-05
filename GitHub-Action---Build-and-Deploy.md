## build and deploy
This GitHub Action builds and deploys the production version of SSW.Rules.  
  
### 🔁 When It Runs

- **On push** to any `release/*` branch — for automated production releases.
    
- **Manually**, via the **"Run workflow"** button — useful for redeploying or toggling the `should_generate_commit_data` option (which controls whether rule history commit data gets regenerated).  
  
### 🏗️ What It Does

This workflow uses two internal reusable templates:

1. `template-build.yml`: Handles build logic
    
2. `template-deploy.yml`: Handles deployment to Azure
    
  
## 🔨 Build Stage (via `template-build.yml`)

The build step does three main things:

### 1. **Generate Commit Data**

If enabled, this step pulls commit history from the `SSW.Rules.Content` repo and generates:

- `history.json`: A snapshot of rule change history
    
- `commits.json`: Author-level commit stats
    

These are stored temporarily as artifacts and used later during the Gatsby build.

### 2. **Build the Gatsby Site**

- Runs the build using the correct env variables and secrets
    
- Uses caching for Gatsby `.cache` and `public/` directories to speed things up
    
- Outputs the built site as an artifact named `build`
    

### 3. **Prepare Infrastructure**

- Compiles Bicep templates to ARM (for Azure deployments)
    
- Uploads these templates as the `infra` artifact  
  
## 🚚 Deploy Stage (via `template-deploy.yml`)

The deploy job picks up where the build left off:

### 1. **Infra Deployment**

- Logs into Azure using credentials from secrets
    
- Deploys ARM templates via Azure CLI (Bicep)
    
- Extracts the resulting Azure **Storage Account name** and **Static Website URL** as outputs
    

### 2. **Upload the Site**

- Downloads the built site from artifacts
    
- Uploads everything to Azure Blob Storage using `azcopy`
    
- Syncs and overwrites existing content with MD5 hash comparison for integrity
    
- The site ends up at the `/rules` path of the static web URL  
  
### ⚙️ Inputs

`should_generate_commit_data: true`

- Default is `true`, but can be toggled manually.
    
- Disabling this is useful when pushing a large content update where commit history isn't relevant.  
  
  
### 🧠 Notes

- **Concurrency**: The deploy job is configured with a concurrency group (`production-deploy`) and `cancel-in-progress: false`, which means only one deployment runs at a time. If a deployment is already in progress, new ones will **wait in a queue** rather than running in parallel.
    
- **Artifacts**: Temporary files like commit data, the Gatsby build output, and infrastructure templates are passed between jobs using GitHub Actions artifacts.
    
- **Build performance**: The workflow uses caching for `.cache` and `public/` to speed up Gatsby builds and avoid unnecessary rebuilds.  
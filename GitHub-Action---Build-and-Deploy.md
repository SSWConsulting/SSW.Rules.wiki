## build and deploy
This GitHub Action builds and deploys the production version of SSW.Rules.  

```mermaid
flowchart TD
    A[Trigger] --> B{Trigger Type}
    B -->|Push to release/*| C1
    B -->|Manual Trigger| C1

    subgraph Build_Stage
        C1[Generate Commit Data]
        C2[Build Gatsby Site]
        C3[Prepare Infrastructure]

        C1 --> C2
        C2 --> C3
    end

    subgraph Deploy_Stage
        D1[Infra Deployment]
        D2[Upload Site]
        
        C3 --> D1
        D1 --> D2
    end

    D2 --> E[Site Available at /rules]

    style A fill:#f9f,stroke:#333,stroke-width:1px
    style B fill:#ccf,stroke:#333,stroke-width:1px
    style C1 fill:#bbf,stroke:#333,stroke-width:1px
    style C2 fill:#bbf,stroke:#333,stroke-width:1px
    style C3 fill:#bbf,stroke:#333,stroke-width:1px
    style D1 fill:#bfb,stroke:#333,stroke-width:1px
    style D2 fill:#bfb,stroke:#333,stroke-width:1px
    style E fill:#cfc,stroke:#333,stroke-width:1px

```

  
### When It Runs

- **On push** to any `release/*` branch — for automated production releases.
    
- **Manually**, via the **"Run workflow"** button — useful for redeploying or toggling the `should_generate_commit_data` option (which controls whether rule history commit data gets regenerated).  
  
### What It Does

This workflow uses two internal reusable templates:

1. `template-build.yml`: Handles build logic
    
2. `template-deploy.yml`: Handles deployment to Azure
    
  
## Build Stage (via `template-build.yml`)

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
  
## Deploy Stage (via `template-deploy.yml`)

The deploy job picks up where the build left off:

### 1. **Infra Deployment**

- Logs into Azure using credentials from secrets
    
- Deploys ARM templates via Azure CLI (Bicep)
    
- Extracts the resulting Azure **Storage Account name** and **Static Website URL** as outputs
    

### 2. **Upload the Site**

- Downloads the built site from artifacts
    
- Uploads everything to Azure Blob Storage using `azcopy`
    
- The site ends up at the `/rules` path of the static web URL  
  
### Inputs

`should_generate_commit_data: true`

- Default is `true`, but can be toggled manually.
    
- Disabling this is useful when pushing a large content update where commit history isn't relevant.  
  
  
### Notes

- **Concurrency**: The deploy job is configured with a concurrency group (`production-deploy`) and `cancel-in-progress: false`, which means only one deployment runs at a time. If a deployment is already in progress, new ones will **wait in a queue** rather than running in parallel.
    
- **Artifacts**: Temporary files like commit data, the Gatsby build output, and infrastructure templates are passed between jobs using GitHub Actions artifacts.
    
- **Build performance**: The workflow uses caching for `.cache` and `public/` to speed up Gatsby builds and avoid unnecessary rebuilds.  
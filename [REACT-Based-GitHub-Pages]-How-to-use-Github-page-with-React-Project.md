(Below commands were performed on Git Bash prompt window)  

### 1. Installing GitHub Page auto-deployment module   
$ npm install gh-pages — save-dev  

### 2. Modifying "package.json"  
*** Add below command lines**  
  
  **"homepage": "https://${username}.github.io/${name_of_repos}",**  
  "scripts": {  
    **"predeploy": "npm run build",**  
    **"deploy": "gh-pages -d build",**  
...  
}  

### 3. Build & Deploy
$ npm run deploy  
If you can check "Published" message on your prompt, it indicates that it has been successfully completed.  
  
### 4. Configuring Pages in Settings menu  
 1) Pages > Build and deployment > Branch > ${project_main_branch} > Save  
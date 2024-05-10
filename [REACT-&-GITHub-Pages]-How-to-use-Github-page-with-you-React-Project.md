(Below commands were performed on Git Bash prompt window)

**1. Changing the name of main repository**
 1) Change the name of your repos like below
   -  ${username}.github.io

**2. Installing GitHub Page auto-deployment module**
$ npm install gh-pages — save-dev

**3. Modifying "package.json"**
 1) Add below command lines ("scripts" is already exist line)
  **"homepage": "https://${username}.github.io",
  "scripts": {
    **"predeploy": "npm run build",**
    **"deploy": "gh-pages -d build",**
...
}**

**4. Build & Deploy** 
$ npm run deploy

If you can check "Published" message on your prompt, it indicates that it has been successfully completed.

**5. Configuring Pages in Settings menu**
 1) Pages > Build and deployment > Branch > gh-pages > Save
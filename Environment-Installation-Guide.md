## Dev Environment Installation Instructions

### Windows Dev Environment Setup
1. Install docker desktop for windows 
>  * https://docs.docker.com/desktop/install/windows-install/
2. Install visual studio code for windows   
> * https://code.visualstudio.com/Download
3. Open VS Code and follow instructions to install docker extension. 
> * https://code.visualstudio.com/docs/containers/overview 
4. Continue to repository setup section

### Linux Dev Environment Setup
1. Install docker desktop for linux, make sure to select option for respective distribution
> * https://docs.docker.com/desktop/install/linux-install/ 
2. Install visual studio code for linux, choose installation method best for distribution    
> * https://code.visualstudio.com/Download 
3. Open VS Code and follow instructions to install docker extension. 
> * https://code.visualstudio.com/docs/containers/overview 
4. Continue to repository setup section

### Mac Dev Environment Setup
1. Install docker desktop for linux, make sure to select option for respective distribution          
> * https://docs.docker.com/desktop/install/mac-install/ 
2. Install visual studio code for linux, choose installation method best for distribution
> * https://code.visualstudio.com/Download 
3. Open VS Code and follow instructions to install docker extension. 
> * https://code.visualstudio.com/docs/containers/overview 
4. Continue to repository setup section

## Repository Setup

1. Make sure that you have followed the dev environment instructions above on dev environment installation.
2. Clone the repository using the following command    
> * git clone git@github.com:Roommate-Budget-Helper/budget-helper-full-stack-app.git

_if you do not have SSH key setup for GitHub, follow this guide before running the above command:_

> * https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account
3. Open VSCode
4. Make sure you have the following extensions installed by going to the extensions tab:
> * Docker
> * Remote Development
5. Open the command palette (⌘+shift+p or ctrl+shift+p)
6. Type `Remote Containers: Open Folder in Container` and select the option
7. Select the option
8. Open the repository you cloned with the file selection window
9. It should now start opening the container and creating the dev container

_NOTE: Make sure in the docker container that your user has permissions to edit files. If given a warning when creating or editing files in the docker container use sudo chown -R $USER <directory-name>_

### Creating the .env File
1.  Create a file in the app folder called `.env` with the following values:
> * `# Note that not all variables here might be in use for your selected configuration`
> * `# When adding additional env variables, the schema in /env/schema.mjs should be updated accordingly`
> * `# Prisma`
> * DATABASE_URL=postgresql://postgres:postgres@host.docker.internal
> * `# Next Auth`
> * NEXTAUTH_SECRET=`<super-secret-key-here>`
> * NEXTAUTH_URL=http://localhost:3000
> * `# Next Auth Cognito`
> * COGNITO_CLIENT_ID=`<cognito-id-here>`
> * COGNITO_USER_POOL=`<user-pool-id-here>`
> * `# Google Credentials`
> * GOOGLE_CLIENT_ID=`<google-client-id-here>`
> * GOOGLE_CLIENT_SECRET=`<google-client-secret-here>`
> * S3_BUCKET_NAME=roommate-budget-helper
2. While in the app folder run `npm install`

### Commands
> * Make sure the terminal is in the app/ folder before running a command.
> * `npm run dev` => Runs the development server
> * `npm run test` => Runs the jest test suite
> * `npm run e2e` => Runs the cypress test suite
> * `npm run lint` => Runs the linter
> * `npm run build` => Runs the build command
> * `npx prisma generate` => Rebuilds the prisma client for accessing the database from typescript
> * `npx prisma db push` => Synchronize the database with the prisma schema
> * `npx prisma studio` => Opens prisma studio for debugging

### Setting up testing
1. Create a file called `cypress.env.json` in the app folder
2. Enter the following values:
> * `{ "API_KEY": "<replace-this-with-your-actual-api-key>" }`
3. Go to [MailSlurp](https://www.mailslurp.com/) and create an account
4. Copy the API Access key and place it in the `cypress.env.json`

_You should now be able run the project_

5. Run `npx cypress install` in the /app folder to prepare cypress for the first time
6. Setup an X-Server on your host machine and allow connections to localhost:
> * Mac: `brew install --cask Xquartz`. Run `xhost + localhost`
> * Windows: [Xming](https://sourceforge.net/projects/xming/)
> * Linux: Install `xorg-xhost` package if not already on your system. In docker desktop, enable file sharing for `/tmp/.X11-unix` Run `xhost + local:docker`

### Notes for Windows:

* Change your DISPLAY location for xming
> * export DISPLAY=<your ip address>:0
* Run the xming application in your local computer
> * <xming executable location in explorer> :0 -ac
* Run the e2e test in dev container
> * npm run e2e
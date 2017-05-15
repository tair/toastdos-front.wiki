### Setting Up Your Environment

Before getting started you must have NodeJS and NPM installed. (They usually come packaged together).

After cloning the repo, cd into the project directory and run `npm install`. This will install all required dependencies for the project to run, the first install might take a few minutes.

If you peak inside the `package.json` file you'll see the list of dependencies. This is where the nom install command reads from to resolve what dependencies to install.

This is pretty much everything needed to start developing for the client locally.

### Starting the Development Server

Once you've installed all the dependencies. You can simply run `npm start` in the project root and the development server will start.

Once your frontend is done compiling you'll be able to browse it at [http://localhost:8080](http://localhost:8080). As you save changes to your code, it should automatically refresh your browser to reflect your changes, you do not need to restart the development server each time you change your code.

**The default development expects the backend to also be running locally at port 3000. See the config folder for where this is set.**
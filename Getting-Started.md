### Setting Up Your Environment

Before getting started you must have NodeJS and NPM installed. (They usually come packaged together).

After cloning the repo, cd into the project directory and run `npm install`. This will install all required dependencies for the project to run, the first install might take a few minutes.

If you peek inside the `package.json` file you'll see the list of dependencies. This is where the npm install command reads from to resolve what dependencies to install.

This is pretty much everything needed to start developing for the client locally.

### Generate Orcid App Config

GOAT uses OAuth with ORCID for authentication. In order for users to authenticate with your app, you'll need to set some configuration options.

Running `node ./scripts/generate_orcid_file.js` will generate a boilerplate orcid config file in your `resources/` directory called `orcid_public_info.json`. If you open this file up you can edit it with the appropriate details. The client config only needs the redirect URL. See backend docs for setting up an orcid App [here](https://github.com/tair/toastdos-back/wiki/Setting-Up-Your-Environment).
- Set "authUrl": to the url provided by the “Authorize URL” information on the ORCID site

### Starting the Development Server

Once you've installed all the dependencies, simply run `npm start` in the project root and the development server will start.

Once your frontend is done compiling you'll be able to browse it at [http://localhost:8080](http://localhost:8080). As you save changes to your code, it should automatically refresh your browser to reflect your changes, you do not need to restart the development server each time you change your code.

**The default development expects the backend to also be running locally at port 3000. See the config folder for where this is set.**
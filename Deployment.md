Deploying the toast dos front end is a relatively simple process. GOAT is automatically deployed from the `development` branch to an AWS EC2 instance via Travis CI.

### Deploying changes


### Server Structure

If you SSH into the server you'll see a few files and directories in the `ec2-user` home directory. These are used as part of the deployment process. What they mean and their role in the deployments is explained here.

* **db_env_vars**
  * This is a text file that contains the values of the environment variables that the server reads from to connect to the database. The database is provided by the AWS RDS service. The host, port, user, and database name are defined here. If you want to manually run any scripts that touch the database, make sure you `source` this file to set the proper variables. 
* **resources/**
  * This folder contains the resource files (configuration, etc.).

### Managing the Deployed Instances

The frontend is built in its deployment working directory, and the resulting static files are copied to an nginx web root. That is because the frontend is served as "compiled" static files in production.

#### Nginx configuration

The configuration for Nginx is located at `/etc/nginx/conf.d/toastdos.conf `. Here you'll see the configuration for both the static front and, and the proxy that handles request forwarding to the backend. If you're familiar with NGINX configuration this should be self explanatory, otherwise consult the [NGINX Docs](https://nginx.org/en/docs/) to learn what each of the configuration options is doing. In the current deployment api shouldn't have to touch these files, but that is where they are located should the need come up.

#### Systemd

The backend is managed as a service under systemd. The unit file for configuring how systemd managed is can be found at `/etc/systemd/user/toastdos-back.service`. If any of the production database variables need to be changed, edit them here.

You can restart the app manually with `sudo systemctl restart toastdos-back`.

Stop it with `sudo systemctl stop toastdos-back`.

Start it with `sudo systemctl start toastdos-back`.
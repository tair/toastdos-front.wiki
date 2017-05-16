Deploying the toast dos front end is a relatively simple process.

### Logging into AWS

GOAT is deployed on an AWS EC2 instance. In order to push code and change configuration you'll need SSH access to the machine.

If you're allowed to modify any of the deployments you should have an AWS account for managing it.
Log in to the AWS management console with your account and be sure your IP or IP range is whitelisted for SSH on the default security group.

You'll also want to add a new key pair to the instance which you will use to log in. Under "Network & Security" in the list on the left of the dashboard is where you can manage key pairs.

From the management console you should be able to view the main ec2 instance. On it's detail page you should find its "elastic ip". This is the IP you should try logging into. Assuming you properly whitelisted your IP and added a key pair for your computer, you should be able to ssh in as the user "ec2-user".

### Deploying changes

The ec2 instance has been set up so that you can push code to it via git and have it deploy. The setup is very simple and significant changes to the code may require more fiddling. 

For deploying a simply change, add a new remote to your local git project, call it what you want, such as `prod` and set its url to `<elasticEC2Address>:deployment-remotes/toastdos-front.git`, replacing `<elasticEC2Address>` with whatever the elastic IP of the ec2 instance is, it will be the same IP you use for connecting via SSH.

If you want to push changes just push to that remote `git push prod master`. 

### Server Structure

If you SSH into the server you'll see a few files and directories in the `ec2-user` home directory. These are used as part of the deployment process. What they mean and their role in the deployments is explained here.

* **db_env_vars**
  * This is a text file that contains the values of the environment variables that the server reads from to connect to the database. The database is provided by the AWS RDS service. The host, port, user, and database name are defined here. If you want to manually run any scripts that touch the database, make sure you `source` this file to set the proper variables. 
* **deployment-remotes/**
  * The actual remote git repos that you push to when deploying are located in here. There is one for the front end and one for the backend.
* **deploy-hooks/**
  * The scripts that get run as git hooks after a new push is made to the deployment remotes are in here. There is one for the front end and one for the backend. These are definitely worth looking at to see EXACTLY what happens when either the front end or backend are deployed. If you edit these scripts, make sure to install them to the remotes so the hooks actually trigger. There is another script in the home directory that does this (explained below)
* **install-hooks.sh**
  * Running this script will copy the scripts in the `deploy-hooks/` folder into the appropriate remote repo. They will get installed as the `post-receive` hook in each repo. You can research what exactly git hooks are and how they work for more information.
* **reset-remotes.sh**
  * Running this script will reset the remotes to a clean repo without any history. If a deployment failed and you are unable to push again, running this will set it to a fresh state. If you run this be sure to run the `install-hooks.sh` script afterwards as the installed hooks will be erased as well.
* **resources/**
  * This folder contains the resource files (configuration, etc.) that will be copied to the resources folder of each deployment. Because the deployments are deleted and replaced with fresh clones each time, the resource data is not persisted. The resource files are defined here outside of the deployments and then copied in so they are not deleted when a new deployment happens. There us one folder for the backend and another for the front end. If you explore the contents of the directories you'll find the same files that are in your local development `resources` folders for the front end and back end.
* **deployments/**
  * This is where the actual cloned and active deployments are. If you inspect the scripts in the `deploy-hooks/` directory you'll see exactly how the contents of this directory get created (and destroyed) with each deployment. There are current deployments and copies of the old deployment for both the front end and backend. When a new deployment happens, the current deployment becomes the "old" deployment and a fresh clone of the remotes becomes the new active deployment. (Again, reading the deploy hooks scripts should make it very cleat what goes on here).

### Managing the Deployed Instances

If you read through the deployment scripts in `deploy-hooks.' you'll notice that the backend and frontend work a bit differently in production.

The frontend is built in its deployment working directory, and the resulting static files are copied to an nginx web root. That is because the frontend is served as "compiled" static files in production.

#### Nginx configuration

The configuration for Nginx is located at `/etc/nginx/conf.d/toastdos.conf `. Here you'll see the confutation for both the static front and, and the proxy that handles request forwarding to the backend. If you're familiar with NGINX configuration this should be self explanatory, otherwise consult the [NGINX Docs](https://nginx.org/en/docs/) to learn what each of the configuration options is doing. In the current deployment api shouldn't have to touch these files, but that is where they are located should the need come up.

#### Systemd

The backend is managed as a service under systemd. The unit file for configuring how systemd managed is can be found at `/etc/systemd/user/toastdos-back.service`. If any of the proud lion database variables need to be changed, edit them here.

You can restart the app manually with `sudo systemctl restart toastdos-back`.

Stop it with `sudo systemctl stop toastdos-back`.

Start it with `sudo systemctl start toastdos-back`.
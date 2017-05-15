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

If you SSH into the server you'll see a few files and directories. These are used as part of the deployment process.

TODO explain server structure.

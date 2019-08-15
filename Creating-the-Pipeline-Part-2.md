Go back to the overview of your pipeline and klick on the gear in the right corner of the **DEPLOY Stage**, then klick on **Configure Stage**.

Now open the tap **Environment properties**. Add a secure property with the name DOCKER_USERNAME and the value iamapikey. Add a secure property with the name DOCKER_PASSWORD and an API-Key as your value (You can generate one here). Add a text property with the name SERVER1 and the IP-Address of your Hyper Protect Server as its value.

Go back to the JOBS tap.
Remove the Rolling Deploy Stage. Create four new Deploy Stages and name them Prepare, Deploy, Availability Test and Info. Set all four to use the custom docker image **sshimge**, just like you did in part one. Now we set the code for these four stages.

For Prepare enter the following script code:

`ssh -t -t root@$SERVER 'docker stop acmeair_web_001'`

`ssh -t -t root@$SERVER 'docker rm acmeair_web_001'`

`ssh -t -t root@$SERVER 'docker ps'`

For Deploy enter the following script code:

`ssh -t -t root@$SERVER 'docker login -u iamapikey -p $DOCKER_PASSWORD uk.icr.io'`

`ssh -t -t root@$SERVER 'docker pull uk.icr.io/hansdocker/acmeair'`

`ssh -t -t root@$SERVER 'docker run -d -P -p 9080:9080 --name acmeair_web_001 --link mongo_001:mongo uk.icr.io/hansdocker/acmeair'`

For Availability Test enter the following script code:

`#!/bin/bash`

`if curl -ivs  http://$SERVER:9080`

`then echo "Server is UP"`

`else`

`echo "Server is down" 1>&2`

`fi`

For Availability Test enter the following script code:

`ssh -t -t root@$SERVER 'docker ps'`

`echo http://$SERVER:9080`

Now go back to your Toolchain overview and press the play button on your Deploy Stage to see if your toolchain is working. After it finished you should be able to klick on the Info Stage to see your logs. There will be a link to the AcmeAir website running on the Hyper Protect Virtual Server
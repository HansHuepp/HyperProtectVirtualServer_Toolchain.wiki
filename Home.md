 Custom Docker Image as your **Builder type**. Enter the name of your sshimage form your Cloud Container Registry.
Now klick on **ADD JOB** and select **Deploy**.
Choose the Custom Docker Image as your **Builder type**. Enter the name of your sshimage form your Cloud Container Registry.
Now open the tap **Environment properties**. Add a secure property with the name **DOCKER_USERNAME** and the value **iamapikey**. Add a secure property with the name **DOCKER_PASSWORD** and an API-Key as your value (You can generate one [here](https://cloud.ibm.com/iam/apikeys)). Add a text property with the name **SERVER1** and the IP-Address of your Hyper Protect Server as its value.

The following steps are specific to the nodejs version of [AcmeAir](https://github.com/acmeair/acmeair-nodejs) but it should be easy to alter these steps for different Programms.
Go back to **Jobs** and open your **Build Stage** and enter the following Codelines in the Build Script window:

`ssh -t -t $SERVER_1 'rm -r acmeair-nodejs'`

`ssh -t -t $SERVER_1 'git clone https://github.com/acmeair/acmeair-nodejs.git'`

`ssh -t -t $SERVER_1 'cd acmeair-nodejs && docker build -t acmeair/web .'`

Go back to Jobs and your Deploy Stage and enter the following Codelines in the Build Script window:

`ssh -t -t $SERVER_1 'docker login -u iamapikey -p $DOCKER_PASSWORD uk.icr.io'`

`ssh -t -t $SERVER_1 'docker tag acmeair/web uk.icr.io/hansdocker/acmeair'`

`ssh -t -t $SERVER_1 'docker push uk.icr.io/hansdocker/acmeair'`

Now go back to your Toolchain overview and press the play button on your Build Stage to see if your toolchain is working. After it finished you should see the sshimage in form of a docker image in your IBM Container Registry.

## Creating the Pipeline Part 2

Go back to the overview of your pipeline and klick on the gear in the right corner of the **DEPLOY Stage**, then klick on **Configure Stage**.

Now open the tap **Environment properties**. Add a secure property with the name DOCKER_USERNAME and the value iamapikey. Add a secure property with the name DOCKER_PASSWORD and an API-Key as your value. Add a text property with the name SERVER1 and the IP-Address of your Hyper Protect Server as its value.

Go back to the JOBS tap.
Remove the **Rolling Deploy** stage. Create four new Deploy Stages and name them Prepare, Deploy, Availability Test and Info. Set all four to use the custom docker image **sshimge**, just like you did in part one. Now we set the code for these four stages.

For **Prepare** enter the following script code:

`ssh -t -t root@$SERVER 'docker stop acmeair_web_001'`

`ssh -t -t root@$SERVER 'docker rm acmeair_web_001'`

`ssh -t -t root@$SERVER 'docker ps'`

For **Deploy** enter the following script code:

`ssh -t -t root@$SERVER 'docker login -u iamapikey -p $DOCKER_PASSWORD uk.icr.io'`

`ssh -t -t root@$SERVER 'docker pull uk.icr.io/hansdocker/acmeair'`

`ssh -t -t root@$SERVER 'docker run -d -P -p 9080:9080 --name acmeair_web_001 --link mongo_001:mongo uk.icr.io/hansdocker/acmeair'`

For **Availability Test** enter the following script code:

`#!/bin/bash`

`if curl -ivs  http://$SERVER:9080`

`then echo "Server is UP"`

`else`

`echo "Server is down" 1>&2`

`fi`

For **Info** enter the following script code:

`ssh -t -t root@$SERVER 'docker ps'`

`echo http://$SERVER:9080`

Now go back to your Toolchain overview and press the play button on your Deploy Stage to see if your toolchain works.

After it finished you should be able to klick on Info in the list of your stages to see your logs. There will be a link to the AcmeAir website running on your Hyper Protect Virtual Server.

You can easily add more servers by simply duplicating the Deploy Stage and changing the IP address in the Environment properties to your new Server.

This Video shows the function of the code an the toolchain running: https://www.youtube.com/watch?v=CiP9Lvk5480&feature=youtu.be

## More information
If you want to know more about the IBM Delivery Pipeline and Toolchain you can find more information [here](https://cloud.ibm.com/docs/services/ContinuousDelivery?topic=ContinuousDelivery-deliverypipeline_about)
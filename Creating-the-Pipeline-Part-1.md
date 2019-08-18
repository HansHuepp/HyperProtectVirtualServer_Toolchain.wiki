Go to  https://cloud.ibm.com/devops/ and create a  Cloud Foundry Toolchain.
Link the Git Repository with the code you want to use and enter an API-Key (if you don't have one you can generate one).
After creating your Toolchain you should see a dashboard where you can configure multiple elements.
Klick the Button with the label **Delivery Pipeline**.
You will see the two stages of your Pipeline.

Klick on the gear in the right corner of the **BUILD** Stage, then klick on **Configure Stage**.
Choose the Custom Docker Image as your **Builder type**. Enter the name of your sshimage form your Cloud Container Registry.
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
Go to  https://cloud.ibm.com/devops/ and create a  Cloud Foundry Toolchain.
Set the Git Repository with the code you want to use and enter an API-Key (if you don't have one you can generate one)
After creating your Toolchain you should see its dashboard where you can configure multiple elements.
Klick Button with the label Delivery Pipeline.
You will see the two stages of your Pipeline.

Klick on the gear in the right corner of the **BUILD** Stage, then klick on **Configure Stage**.
Chose the Custom Docker Image as your **Builder type** and enter the name of the sshimage in your cloud.
Now klick on **ADD JOB** and select **Deploy**.
Chose the Custom Docker Image as your **Builder type** and enter the name of the sshimage in your cloud.
Now open the tap **Environment properties**. Add a secure property with the name **DOCKER_USERNAME** and the value **iamapikey**. Add a secure property with the name **DOCKER_PASSWORD** and an API-Key as your value (You can generate one [here](https://cloud.ibm.com/iam/apikeys)). Add a text property with the name **SERVER1** and the IP-Address of your Hyper Protect Server as its value.

The following steps are specific to the nodejs version of [AcmeAir](https://github.com/acmeair/acmeair-nodejs):

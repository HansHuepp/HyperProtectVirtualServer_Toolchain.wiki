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
It should look like this:
![](https://dl.boxcloud.com/api/2.0/internal_files/507912605486/versions/537835270427/representations/png_paged_2048x2048/content/1.png?access_token=1!SJgHIr8zzxLyEyH7K5u0I3DNXkj91R2np16v20SovKbWkPKdXRojQzkEniH3Jk22U0ev6Yb0krepaI2IRQtW23cvujjTglmtRS82-HD1qNEmYTH9NM880dm3VpEz1qeJVNWxKiwJMaaGYO4c2Tw2o8A6m6CLm2Ycc-3a3IoQUeKH_5zSVgR1lT_PyCgiuNcMGAuKrU_OZdQLspaQq-gKb40QHyC_ZUjPmGrjYONKt8P0Xp1zUDBuZ04VGR8EOz9vdbZLRau_9gk6_9H2smHMHyeKV0SgYDIcPHQhpbAkEKSSoDnoYwmJPUcWtmYXQnfh5TtjZCXJc-9xFg4OJJ9JbG27Agv1zQNul_XhUj0NbbOtN4Ld5bCnkIwRqzPluanEAlHNff860oxKmAb2-YLMdz6CqHjxQsEWuzZouvPvKgOJgCqhlZXzmZd47b5C0jdRFqmNLwT1DF9KI96L6imkGI50i-sqgCemTmBguGfeqNvqnsEq_dkJ5bmbmLm0nN2dlA71poB4nXaG8C9YMgOsg0qHjTJ7_-by_TpTVragwNI7BbEDd8RD2fjyI-830xQRXw..&box_client_name=box-content-preview&box_client_version=2.16.0)

After it finished you should be able to klick on Info in the list of your stages to see your logs. There will be a link to the AcmeAir website running on your Hyper Protect Virtual Server.

You can easily add more servers by simply duplicating the Deploy Stage and changing the IP address in the Environment properties to your new Server.

This Video shows the function of the code an the toolchain running: https://www.youtube.com/watch?v=CiP9Lvk5480&feature=youtu.be

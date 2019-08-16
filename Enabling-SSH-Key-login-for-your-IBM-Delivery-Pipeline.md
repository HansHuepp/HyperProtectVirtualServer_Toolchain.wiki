To enable the toolchain to deploy on custom servers we use a custom docker image running linux, which stores the SSH-Keys. It will be used to send commands onto your server. More on this later.

To generate this docker image download the sshimage folder from this git repository to your Desktop.
Now use Shift+Command+G in Finder (on Mac)or Windows+R on your Desktop (Windows) to open the **Go to Folder** search mask. Enter `~/.ssh/` or `/.ssh/`.
A folder should open with three text files called id_rsa, id_rsa.pub and known_hosts inside.
Copy this three files in the sshimage folder on your desktop.

Now open the command line interface and navigate into this folder. Run the command `docker build .`. Docker creates an image with a small linux version and your keys in place. With the command `docker image ls` you should be able to see your newly created image. 

Next you have to 
tag (`docker tag <local_image> us.icr.io/<my_namespace>/<my_repo>:<my_tag>`) and 
upload (`docker push us.icr.io/<my_namespace>/<my_repo>:<my_tag>`) 
your image to the the IBM Container Registry.

More details: https://cloud.ibm.com/kubernetes/registry/main/start
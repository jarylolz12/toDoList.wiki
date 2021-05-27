# Infra Docs

This Documentation are some of the works of the DevOps that covers the ff:

 - Manual Deployment of the projects
 - Migration in Database
 - VM setup for new devs

## VM setup for new devs
Before connecting to the instance, Make sure you authenticate your service account in your gcloud SDK local machine.

### Connect to VM via gcloud command:
```
gcloud compute ssh --project=<project_id> --zone=<project_zone> <vm_instance_name>
```

*Replace*: 
- <project_id> - google cloud project id.
- <project_zone> - google cloud project zone.
- <vm_instance_name> - name of the compute engine.

>**Eggsample**: gcloud compute ssh --project=blaggo-training --zone=us-central-1 my-default-instance 

### Go setup:
Go in the VM instance is already installed, But for those user who will use the VM for the first time, we need configure first the environment variables in order for it to run.

This command will give us the location where the Go compiler is installed.
```
which go
```

After confirming the Go location, we will go the `$HOME` directory and add set the Go environment variables in `/.profile` to be able to do Go commands. We will use `vim` in adding the Go environment variables but you can use any terminal based editor if you are not comfortable using `vim`.

The commands below will do the following:

We need to redirect to the `$HOME` directory:
```
cd $HOME
```

Then look for the hidden file `.profile`:
```
ls -la 
```

Next, edit the `.profile`:
```
vim .profile
```

> **WARNING:** when we are inside the `.profile`, do not edit/change any of the default scripts otherwise the entire setup will not work properly.

And, add the Go environment variables at the last line of the file then save:
```
export GOROOT=/usr/local/go
export GOPATH=/mnt/disks/data/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH
```

After saving, the Go environment variables will not work just yet, we have to tell the VM about the changes in `.profile`. To do this we have to:

```
source ~/.profile
```
Finally, we can now verify if Go is completely configured by doing:
```
go env
```
or
```
go version
```

### Docker Setup (for container registry):
Docker in VM instance is also installed but we have to configure the Docker first in order for it to run. To confirm/verify the installation/version of Docker, use:
```
docker -v
```

After confirming the version/installation of Docker, we need to add our user in `docker groups`, copy the VM's service account in `$HOME` directory, authenticate the VM's service account in VM's gcloud SDK, integrate the Docker to Google Cloud, and enable the container registry API in google cloud.

The commands below will do the following:

Add the the `$USER` to Docker groups:
```
sudo usermod -a -G docker ${USER}
```
>**NOTE:** If password is asked just input your local computer's password

Then, copy the VM's service account to the `$HOME` directory:
```
cd $HOME && \
cd .. && \
cd zje-arr && \
sudo cp credentials.json $HOME && \
cd $HOME
```
Next, check if the `credentials.json`(VM's service acount credential) is successfully copied to your `$HOME` directory:
```
ls
```
After confirming, authenticate the VM's service account in our gcloud SDK:
```
gcloud auth activate-service-account arvo-project-vm@arvo-project.iam.gserviceaccount.com --key-file=./credentials.json
```
> **NOTE:** You must be in your `$HOME` directory and successfully copied the `credentials.json` file before running the command above.

Then, configure the gcloud SDK using the VM's credentials and follow the instructions given by the gcloud:
```
gcloud init
```

Afterwards, Integrate the Docker into our google cloud:
```
gcloud auth configure-docker
```
Finally, enable the google cloud container registry API:
```
gcloud services enable containerregistry.googleapis.com
```


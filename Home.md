# Infra Docs

This Documentation are some of the works of the DevOps that covers the following:

 - Manual Deployment of the projects
 - Migration in Database
 - VM setup for new devs

This VM instance was created for manual deployment and other operations that would require time/day to finish without using the Dev's local machine for executing. example - data scraping

## VM setup for new devs

Before connecting to the instance, Make sure you authenticate the VM's service account in your gcloud SDK local machine. The service account file(credentials.json) is pinned and can be located in our telegram backend page.
### Connect to VM via gcloud command:
```
gcloud compute ssh --project=<project_id> --zone=<project_zone> <vm_instance_name>
```
*Replace*: 
- <project_id> - google cloud project id.
- <project_zone> - google cloud project zone.
- <vm_instance_name> - name of the compute engine.

***
### Git/GitHub Setup:
Before doing the Go setup, We must first setup our `Git`. By default `Git` and `gcloud` are already installed along with the creation of the instance. To make sure that the `Git` and `gcloud` are installed, run the commands below:
```
gcloud -v
```
```
git version
```

For Git/GitHub setup, refer to this link below. It will help us setup the connection between Git and GitHub to be able to clone/pull to the repositories.

[https://drive.google.com/drive/u/0/folders/1xmeA9RVOaifa5rNxfiMLpqeEdO34QW7C](https://drive.google.com/drive/u/0/folders/1xmeA9RVOaifa5rNxfiMLpqeEdO34QW7C)

***

### Go setup:
Go in the VM instance is already installed, But for those user who will use the VM for the first time, we need configure first the environment variables in order for it to run. The commands below will give us the location where the Go compiler is installed:
```
which go
```
```
cd /usr/local/ && ls
```
After confirming the Go location, we will go the `$HOME` directory and add the Go environment variables in `/.profile` to be able to do Go commands. We will use `vim` in adding the Go environment variables but you can use any terminal based editor if you are not comfortable using `vim`.

The steps and commands below will help us setting up Go.
1. Go to the `$HOME` directory
```
cd $HOME
```

2. Look for the hidden file `.profile`:
```
ls -la 
```

3. Once found, edit the `.profile`:
```
vim .profile
```
> **WARNING!:** when we are inside the `.profile`, do not edit/change any of the default scripts otherwise the entire setup will not work properly.

4. Add the Go environment variables at the last line of the `.profile` then save:
```
export GOPATH=/mnt/disks/data/go
export PATH=$GOPATH/bin/
```
optionally, we can define the $GOROOT:
```
export GOROOT=/usr/local/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH
```

5. Update the VM about the changes in `.profile`.:
```
source ~/.profile
```

6. Verify if Go is completely configured by either doing:
```
go env
```
```
go version
```
7. Go to your personal directory (this is where you will put your files that you might need.)
```
cd /mnt/disks/data/${USER}
```
> **NOTE**:
>
> our go directory can be found here `/mnt/disks/data/go` we have to make our go package in one directory in order to save the VM's space.
>
> We will try to avoid using our `$HOME` directory in VM as this disk drive is already low in space. Optionally, we can keep our VM's credential(.json file) in our `$HOME` directory. If you have a large file in your `$HOME` directory or if you want to keep your files(regardless of its size), use the `/mnt/disks/data/${USER}` directory.
***

### Docker and gcloud Setup (for container registry):
Docker in VM instance is also installed but we have to configure the Docker first in order for it to run. To confirm/verify the installation/version of Docker, use:
```
docker -v
```

After confirming the version/installation of Docker, we need to add our user in `docker groups`, copy the VM's service account in `$HOME` directory, authenticate the VM's service account in gcloud SDK, integrate the Docker to Google cloud, and enable the container registry API.

The steps and commands below will help us setting up Docker and gcloud:

**_DOCKER_**

1. Add the the `$USER` to Docker groups:
```
sudo usermod -a -G docker ${USER}
```
>**NOTE:** If password is asked just input your local computer's password


2. Copy the VM's service account to the `$HOME` directory:
```
cd $HOME && \
cd .. && \
cd zje-arr && \
sudo cp credentials.json /mnt/disks/data/${USER} && \
cd /mnt/disks/data/${USER}
```

3. Check if the `credentials.json`(VM's service acount credential) is successfully copied to `/mnt/disks/data/${USER}` directory:
```
ls
```
> **NOTE:** In order to execute the next command successfully, you must be in `$HOME` directory and copied the `credentials.json` file in the same directory.

**_GCLOUD_**

4. Authenticate the VM's service account in our gcloud SDK:
```
gcloud auth activate-service-account arvo-project-vm@arvo-project.iam.gserviceaccount.com --key-file=./credentials.json
```

5. Configure the gcloud SDK using the VM's credentials and follow the instructions given by the gcloud:
```
gcloud init
```

6. Authenticate the Docker into our google cloud:
```
gcloud auth configure-docker
```

7. Enable the google cloud container registry API:
```
gcloud services enable containerregistry.googleapis.com
```
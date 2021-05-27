# Infra Docs

This Documentation are some of the works of the DevOps that covers the ff:

 - Manual Deployment of the projects
 - Migration of Datas in Database
 - VM Setup for New Devs

## VM Setup for New Devs
before connecting to the instance, Make sure you authenticate your service account in your gcloud SDK.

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
Go in the VM instance is already installed, But as new user who will use the VM for the first time, you need configure first the environment variables in order for it to run.

This command will give you the location where the Go compiler is installed.
```
which go
```

After confirming the Go location, go your `$HOME` directory and add the Go environment variables in `/.profile`. We will use `vim` in adding the Go environment variables but you can use any terminal based editor if you are not comfortable using vim.

The following commands will do the following:

Redirect you to your home directory:
```
cd $HOME
```

To locate the `.profile` file. This file is hidden in your home directory:
```
ls -la 
```

Edit the .profile:
```
vim .profile
```

> **WARNING:** when you are inside the `.profile`, do not edit any of the default scripts otherwise the entire setup will not wok properly.

Add the Go environment variables at the last line of `.profile`:
```
export GOROOT=/usr/local/go
export GOPATH=/mnt/disks/data/go
export PATH=$GOPATH/bin:$GOROOT/bin:$PATH
```


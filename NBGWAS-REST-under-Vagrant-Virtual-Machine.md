[vagrant]: https://www.vagrantup.com/
This page describes how to launch NBGWAS REST service under a Vagrant Virtual Machine.

THIS PAGE MAY CONTAIN ERRORS AND OMISSIONS. YOU HAVE BEEN WARNED

## Requirements

* [Vagrant][vagrant]
* Virtual Box
* At least 8gb of ram
* Git (to download repo)
* Linux/Mac computer (Would also work on windows, but requires other steps to enable ssh access)

### 1) Getting Code

Code can be downloaded by running the following command (if git not available repo can be downloaded and uncompressed)

```Bash
  git clone https://github.com/coleslaw481/nbgwas_rest.git
  cd nbgwas_rest
```

### 2) Launch virtual machine

The command below leverages `Vagrantfile` and `bootstrap.sh` file in the nbgwas_rest repository to configure and launch the virtual machine. 

```Bash
vagrant up
```

### 3) Connect via ssh to virtual machine

After a few minutes the previous command should have exited and the machine will be running. To connect via ssh run the following command:

```Bash
vagrant ssh
```

### 4) Start REST service

From the terminal run the following command:

```Bash
export FLASK_APP=nbgwas_rest
  flask run --host=0.0.0.0
```

Once launched open a browser on your computer to http://localhost:5000/nbgwas and if successful a page with REST documentation should be visible.

### 7)

There are two parts to the nbgwas_rest service, the REST web interface and a task runner `nbgwas_taskrunner.py` In this step we will start the `nbgwas_taskrunner.py`

Open another terminal on your machine and change to the nbgwas_rest directory (same one as in step 1). Once there run these commands:

```Bash
vagrant ssh
nbgwas_taskrunner.py -vvvv --wait_time 1 /tmp
```

Now leave this window aside and try running a job via the REST service.


### 6) Shutdown and destroy the virtual machine

Make sure you have exited vagrant and from the nbgwas_rest repo issue the following command:

```Bash
vagrant destroy
```

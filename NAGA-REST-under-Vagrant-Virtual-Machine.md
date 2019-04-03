[vagrant]: https://www.vagrantup.com/
[virtualbox]: https://www.virtualbox.org/

This page describes how to launch NAGA REST service under a Vagrant Virtual Machine.

THIS PAGE MAY CONTAIN ERRORS AND OMISSIONS. YOU HAVE BEEN WARNED

## Requirements

* [Vagrant][vagrant]
* [Virtual Box][virtualbox]
* At least 8gb of ram
* Git (to download repo)
* Linux/Mac computer (Would also work on windows, but requires other steps to enable ssh access)

### 1) Getting Code

Code can be downloaded by running the following command (if git not available repo can be downloaded and uncompressed)

```Bash
  git clone https://github.com/idekerlab/naga-gwas-rest.git
  cd naga-gwas-rest
```

### 2) Launch virtual machine

The command below leverages `Vagrantfile` and `bootstrap.sh` file in the naga-gwas-rest repository to configure and launch the virtual machine. 

```Bash
vagrant up
```

### 3) Connect via ssh to virtual machine

After a few minutes the previous command should have exited and the machine will be running. To connect via ssh run the following command:

```Bash
vagrant ssh
```

The above command should have connected the terminal to the virtual machine.

### 4) Start naga_taskrunner.py

Now that we are on the virtual machine from the previous invocation of `vagrant ssh`, run the following command to start the `naga_taskrunner.py`:

```Bash
screen
sudo -u apache /bin/bash
export PATH=/opt/miniconda3/bin:$PATH
naga_taskrunner.py -vv --nodaemon --wait_time 1 --protein_coding_dir /var/www/nbgwas_rest/tasks/protein_coding_dir /var/www/nbgwas_rest/tasks
# Type <Ctrl>-a d to exit screen and screen -r to resume
```

Once `naga_taskrunner.py` is running launched open a browser on your computer to 

http://localhost:8081/ 

and if successful the full application should be visible.

### 5) Shutdown and destroy the virtual machine

Make sure you have exited vagrant and from the naga-gwas-rest repo issue the following command:

```Bash
vagrant destroy
```

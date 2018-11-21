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

### 2) Launch Virtual Machine

Vagrant 

```Bash
vagrant up

```

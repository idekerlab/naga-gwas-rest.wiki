# To make an update for NAGA web service:
## 1) Change on UI:
  * commit the change
  * tag version
  * npm run build
  * make a folder under /html with the name of the version x.x.x
  * copy build/* to x.x.x
  * change the index.html point to x.x.x
## 2) change on service:
  1. For stage, you can make the .whl locally and copy the .whl to stage and uninstall the previous one and install the new one.
  2. For production. Make a PyPI release (See wiki notes for more instruction). 
      * become root
      * ps -elf | grep naga # this is to check process running naga. 
      * kill <ID> # ID running naga
      * pip uninstall naga-gwas-rest
      * pip install naga-gwas-rest # assuming new version PyPI is deployed 
      * service httpd restart # restart the service
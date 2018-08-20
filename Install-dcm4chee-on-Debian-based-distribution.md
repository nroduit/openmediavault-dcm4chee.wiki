## Install/Upgrade dcm4chee and Weasis ##

1. Download the latest dcm4chee-mysql_x.x.x_all.deb and dcm4chee-weasis_x.x.x_all.deb at https://github.com/nroduit/openmediavault-dcm4chee/releases
1. `sudo apt-get install mysql-server`   
1. `sudo dpkg -i dcm4chee-mysql_x.x.x_all.deb`   
   => may have dependency errors, execute the next command to install the dependencies.     
   `sudo apt-get -f install`
1. `sudo dpkg -i dcm4chee-weasis_x.x.x_all.deb`

Start the PACS:
`sudo /etc/init.d/dcm4chee start`

CLI for PACS management (restart PACS): `sudo /etc/init.d/dcm4chee {status|start|stop|restart}`     
CLI for current log: `tail -f /var/lib/dcm4chee/server/default/log/server.log`

## [[Configuration of dcm4chee|Configuration-of-dcm4chee]]

## Remove dcm4chee and Weasis ##

1. `sudo /etc/init.d/dcm4chee stop`
1. `sudo apt-get remove dcm4chee-weasis` or `sudo dpkg -r dcm4chee-weasis`
1. `sudo apt-get remove dcm4chee-mysql` or `sudo dpkg -r dcm4chee-mysql`      
  => will remove the binaries, but not the configuration or data files created by dcm4chee-mysql. It will also leave dependencies installed with it on installation time untouched.
  

Note: for removing all the files (including the generated files), type `sudo apt-get purge dcm4chee-mysql` or `sudo dpkg -P dcm4chee-mysql`. This will remove about everything regarding the package dcm4chee-mysql (all the content of /var/lib/dcm4chee/ and drop the mysql database), but not the dependencies installed with it on installation. Both commands are equivalent. If you use the default image directory located in the installed directory (/var/lib/dcm4chee/archive), all the images will be deleted.

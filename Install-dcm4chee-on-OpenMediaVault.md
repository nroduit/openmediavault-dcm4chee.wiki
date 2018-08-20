**WARNING**: database issue with Openmediavault 4.1 (in debian 9 mysql is replaced with mariadb which has different behaviors)

root@openmediavault:~# mysql -u root pacsdb < /var/lib/dcm4chee/sql/create.mysql     
ERROR 1709 (HY000) at line 23: Index column size too large. The maximum column size is 767 bytes.

=> pending resolution of the problem, prefer to [[install dcm4chee on Debian-based distribution|Install-dcm4chee-on-Debian-based-distribution]]


## Prerequisites ##
1. Download iso at https://sourceforge.net/projects/openmediavault/files/4.1.3/
1. Install it and configure it according to your locale and network setting

Note: openmediavault 4 requires at least openmediavault-dcm4chee v4.0.0 or upper.

References for installation:

* http://www.openmediavault.org/
* http://wiki.openmediavault.org/

## Configure openmediavault ##
Once you have installed the system, these are the default access credentials.

* Client (SSH, console)   
  User: root   
  Password: (set during installation)

* WebGUI   
  User: admin   
  Password: openmediavault   

In case of the WebGUI access issue, type the command `omv-firstaid` in a console.

### Activate SSH ###
In Services > SSH, enable, save and apply. 

### Upgrade packages ###
In System > Update Manager, select all the packages and click on "Upgrade".

## Install/Upgrade dcm4chee and Weasis ##
1. Download the latest plugin (openmediavault-dcm4chee_x.x.x_all.deb) at https://github.com/nroduit/openmediavault-dcm4chee/releases
1. In System > Plugin, click on "Upload" and select the file "openmediavault-dcm4chee_x.x.x_all.deb". If upgrading, select the plugin in System > Update Manager and click on "Upgrade".
1. In Services > PACS, click on "Download and install/upgrade dcm4chee"


## [[Configuration of dcm4chee|Configuration-of-dcm4chee]]
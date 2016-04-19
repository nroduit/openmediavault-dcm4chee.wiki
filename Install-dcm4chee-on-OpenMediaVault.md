## Prerequisites ##
1. Download iso at https://sourceforge.net/projects/openmediavault/files/2.1/
1. Install it and configure it according to your locale and network setting

References for installation:

* http://www.openmediavault.org/
* http://wiki.openmediavault.org/
* http://en.jose-crispim.pt/artigos/armazenamento/armaz_art/06_openmediavault.html (old version)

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
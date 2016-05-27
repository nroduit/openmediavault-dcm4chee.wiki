For more information, go to https://dcm4che.atlassian.net/wiki/display/ee2/home 

## Login into web interface
Connect to the Web Interface at http://localhost:8080/dcm4chee-web3/ of the archive using any Web Browser. You should get the User Login Screen. Login in using default Administrator account 'admin', with password 'admin'.

## Change the storage location
* Connect to JBoss's JMX Console at http://localhost:8080/jmx-console/ and login using also the Administrator account 'admin', with password 'admin'.
* Follow the link "group=ONLINE_STORAGE,service=FileSystemMgt" to the configuration page for File System Management service under the "dcm4chee.archive" heading.
* Invoke the operation addRWFileSystem(), with argument dirPath specifying the directory, where the archive shall store received objects/images.

If no Storage File System is configured, the archive will auto-configure dcm4chee-2.xx-xxx/server/default/archive as Storage File System, when receiving the first object/image.

## Optional: Change the default AE Title
* Connect to JBoss's JMX Console at http://localhost:8080/jmx-console/ and login using also the Administrator account 'admin', with password 'admin'.
* Follow the link "service=AE" to the configuration page for AE (Application Entity - a DICOM term for a DICOM node on the network) service under the "dcm4chee.archive" heading.
* Invoke the operation updateAETitle with the old AE Title (DCM4CHEE if unchanged from the default), and new AE Title as parameters.

This will update the following configurations:
* update the retrieve AET of file systems, associated to the current retrieve AET of this node
* update retrieveAETs of all instances, series and studies that have files on these filesystems
* update the entry for the retrieve AE in the AE Configuration
* update the AE Title of all services listed by attribute OtherServiceAETitleAttributesToUpdate

## Optional: Configure image compression
At default configuration, received images are stored as received - in particular, no compression is performed. Lossless compression of received uncompressed images can be activated by attribute "CompressionRules" in the configuration page for the Storage SCP Service (service=StoreScp). E.g. set it to "JLSL", to compress all type of images received from any Storage SCU using JPEG-LS Lossless codec.


## Security
It is recommended to limit the server accessibility to a Local Network (LAN) as dcm4chee 2.x runs on JBoss 4.3. 
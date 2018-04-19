# Welcome to the Webusb.Smartcard.Example wiki!

## browser & device & tools 
 * Google Chrome 65.0.3325.181
 * Au6540 Smart Card Reader
 * wireshark

# WebUSB API
  Read first https://developers.google.com/web/updates/2016/03/access-usb-devices-on-the-web

--- Comming Soon---

# USB Connent
--- Comming Soon---

## Problem Found 

Q: navigator.usb.requestDevice  is not undefined ? 
     
A: https://stackoverflow.com/questions/40908927/trouble-enabling-webusb-in-chrome OR Update Your Google Chrome
 


Q:  “Access denied” while claiming interface with Webusb on chrome ?

A: https://stackoverflow.com/questions/46179569/smartcard-reader-access-denied-while-claiming-interface-with-webusb-on-chrome/46186495#46186495 Remove Driver Use only WINUSB.sys



Q: I use device.claimInterface(2)) got Error ?

A: you must console device.configuartion 
  


## Reference
* https://developers.google.com/web/updates/2016/03/access-usb-devices-on-the-web
* https://ssl.engineering.nyu.edu/blog/2018-01-08-WebUSB
* https://stackoverflow.com/questions/40908927/trouble-enabling-webusb-in-chrome
* https://stackoverflow.com/questions/46179569/smartcard-reader-access-denied-while-claiming-interface-with-webusb-on-chrome/46186495#46186495
* http://www.usb.org/developers/docs/devclass_docs/DWG_Smart-Card_CCID_Rev110.pdf


As part of Haiku beta1, we started building a BLE basic device using BLENano that uses Smartphone to stay connected to its BFF. Device is intended to send rainbows and setting/seeing friends' status.

https://docs.google.com/document/d/1dCmr76uBciy4NFHC2mbyw33ZElRigiVzZxvCOsa2SqU/edit

BEL Device Status Flow - Image showing the brainstorm and initial flow discussion
<img width=400 height=400 src=http://imgur.com/NfdDROU.jpg>

[Link to Video](http://youtu.be/B1qS--DboT4) showing basic status flow (minus slot and decal) communications between two BLENano (Client 3 and Client 4) and Html Test Client (Client0). Cordova app communicates with cloud service to get and update the BLE device status.

BLENano Buzzy-Pixel

https://github.com/mozilla/project_haiku.iot/tree/master/Bluetooth/nRF51822/Arduino/BLE-Buzzy-Pixel

BLE Buzzy-Pixel Cordova App

https://github.com/mozilla/project_haiku.iot/tree/master/Bluetooth/nRF51822/PhoneGap/BLE-Buzzy-Pixel

Status API Service

https://github.com/mozilla/project_haiku_status_api.iot/tree/exp4-noslots

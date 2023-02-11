
***
* This is the CRC cards Wiki page, where we list a number of classes that will be encountered during the implementation of the app.
* Each class has its own responsibilities
* Each class can be associated with other classes by collaboration 

***

## QRcode
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Can be scanned by User Camara for points  | Camara  |
| Has a visual representation (i.e a pokemon look)  | Photo |
| Has a geographical position|geoLocation|
| Has a unique hash value||
| Has a corresponding score generated ||

## Camera
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Can be used to record QR codes by User  | QRcode |
| User can add photos | User |

## User
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Takes photos of QR codes  | QRcode / Camera |
| Has/Update statistics of owned QR codes  | photos |
| Has account information  | Statistics|

## Statistics
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Owned by user | User|
| Shown/own information of collected QR code | QRcode |
|   | photo|

## System
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Gives the user an option to upload the QRcode object and its geolocation (This is mandatory). If it is an ID card declined automatically, however, still assigns points. | User|
| - Has all the found QR codes, with a hash value | Geolocation |
| - Has the Geolocation of the QRcode been found with the distance from the user to that code. | QR codes |
|- Show the Score of these QR codes when found and scanned|Score|
|- Gives out scores to User that finds a specific QRcode||

## Wallet/Records
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| - Tracks all of the QR codes by user| User / QRcode / Geolocation |
| - Tracks the total score value of all QR codes by user | QRcode / User|




## QRcode
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Can be scanned by User Camara for points  | Camara  |
| Has a visual representation (i.e a pokemon look)  | Photo |
|Has a geographical position|Location|
|Has a unique hash value||
|Has a score||

## Camera
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Used to take photos of QR codes by User  | QRcode |
| User can add photos  | User |

## Map
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| show nearby QR code | QRcode  |
| show scores of nearby QR code  | |
| show location of nearby QR code  | |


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




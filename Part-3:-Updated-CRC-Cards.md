
***
* This is the CRC cards Wiki page, where we list a number of classes that will be encountered during the implementation of the app.
* Each class has its own responsibilities
* Each class can be associated with other classes through collaboration 

***

## QRcode
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Can be scanned through User by Camara for earning points  | Camara  |
| Has a visual representation (i.e a pokemon look)  | Photo |
| Has a geographical position|Geolocation|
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
| Can add or remove QR codes from the account| |
| Has user profile Information| |

## Statistics
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Owned by user | User|
| Shown/Owned information of collected QR code(Geolocation or Score etc)| QRcode / Photo / Geolocation |

## Geolocation
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Can be used to store geolocation information corresponding to each QR code | User / QRcode |

## Map
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Show nearby QR codes | QRcode |
| Show points of nearby QR codes|Geolocation|
| Show Geolocation of nearby QR codes||


## LeadingBoard Records
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Tracks all of the QR codes by user with corresponding score | User / QRcode / Geolocation |
| Tracks the total score value of all QR codes by user | QRcode / User|
| Can track or find other Users and its profile through QR code | User |


## Signup Activity
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Allows new player to sign up | User / QRcode / Geolocation |
| Sends information regarding new user to the database | QRcode / User|
| Allows existing player to sign in automatically | User |
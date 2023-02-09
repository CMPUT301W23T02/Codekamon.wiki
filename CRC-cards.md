QRcode
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Can be scanned by User Camara for points  | Camara  |
| Has a visual representation (i.e a pokemon look)  | Photo |
|Has a geographical position|geoLocation|
|Has a unque hash value||
|Has a score||

Camera
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Used to take photos of QR codes by User  | QRcode |
| User can add photos  | User |

User
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Takes photos of QR codes  | QRcode |
| Has/Update statistics of owned QR codes  | photos |
| Has account information  | statistics|

Statistics
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Owned by user | User|
| Shown/own information of collected QR code | QRcode |
|   | photo|

System
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Gives user an option to upload the QRcode object and its geolocation (This is maditory). If it is a ID card decline automatically, however still assign points. | Users|
| - Has all the found QRcodes, with a hash value | Geolocation |
| - Has the Geolocation of the QRcode that has been found with the distance from the user to that code. | QRcodes |
|- Show the Score of these QRcodes when found and scanned|Score|
|- Gives out scores to User that finds a specific QRcode||




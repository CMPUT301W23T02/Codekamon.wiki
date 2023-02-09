Story Review
| ------------- | ------------- |
| I opened my QRHunter app. I see a QR code in my wallet. I indicate I want to add a new |QR code| and 	   		|
| I use the |phone| |camera| to add the QR code. The QR code is |scored| and I’m /told/ that my QR score is 30. 	   	|
| The system prompts me for a |photo| of the object /I/ /scanned/. I /declined/ since this was an ID card. I also 	   	|
| /decline/ |geolocation| because it is in |my wallet|. The |system| /adds/ the 30 points to my total |score| and |records|  	|
| a /hash/ of the QR code. I then see some |stickers| on a pole. I /scan/ it and am told it is worth 1000 points! 	   	|
| I |record| the |geolocation| and /take/ a |photo| of the pole and /save/ it to my |account|. 1000 points wow. 	   		|
| Then I see that other |users| have found this pole as well. So I /open/ the |map| for nearby QR codes and	   		| 
| I see something worth 10000 is 100 meters away so I’m going to head on over there!			   		|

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




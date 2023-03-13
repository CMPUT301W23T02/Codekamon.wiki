# Feedback : CRC cards need to contain database connectivity, view, and activity classes  
***
* This is the CRC cards Wiki page, where we list a number of classes that will be encountered during the implementation of the app.
* Each class has its own responsibilities
* Each class can be associated with other classes through collaboration 

***

## QRcode
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Can be scanned through player by Camara for earning points  | Camara  |
| Has a visual representation (i.e a pokemon look)  |  |
| Has a geographical position|Geolocation|
| Has a unique hash value||
| Has a corresponding score generated ||

## QRcode ScanningActivity
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Player can Scan QRCodes  | Camara  |
| Player has the option to taking or not taking a photo the the scanned code  | PlayerDB, QRCodeDB |
| Player has the option of recording geographical position|Geolocation|
| Adds the scanned code to the database ||


## Player
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Takes photos of QR codes  | QRcode |
| Has/Update statistics of owned QR codes  | QRCodeScanning Activity |
| Has account information  | PlayerDB|
| Can add or remove QR codes from the account| |
| Has player profile Information| |

## Signup Activity
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Allows new player to sign up | User  |
| Sends information regarding new player to the database | PlayerDb|
| Allows existing user to sign in automatically |  |

## PlayerDB
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Stores information regarding the player's info( name, email, no. of scanned codes, highest score etc.)| User, Leaderboard  |
| Information can be accessed by other classes| OtherUsersActivity |

## QRCodeDB
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Owned by user | User|
| Stores information regarding the player's info( name, email, no. of scanned codes, highest score etc.)| Leaderboard  |
| Information can be accessed by other classes| OtherUsersActivity |

## Geolocation
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Can be used to store geolocation information corresponding to each QR code | User / QRcode |

## Maps Activity
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Show nearby QR codes | QRcode |
| Show points/makers that represent QR Code |Geolocation, QRcode|
| Show Geolocation of nearby marker/position of QR Code from Player's position| Geolocation, Player, QR code||


## LeaderBoardActivity
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Displays Global Ranking of players sorted by either Total Score or Higest Scoring unique QRCode | Player  |
| Can see other users profile by clicking on their name | PlayerDB , OtherUserACtivity |

## OtherUserActivity
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Displays the users profile information (name, email, total score etc.) | PlayerDB  |
| Can see the QRcodes scanned by the user by clicking on the QRCode icon | UserCodesActivity |

## UserCodesActivity
|Resbonsibilities|Collaborators|
| ------------- | ------------- |
| Displays the QRCodes(name, score) scanned by the selected player | QRCodeDB  |






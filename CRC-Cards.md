## QR Code
|Responsibilities| Collaborators |
| ------------- | ------------- |
| Keeps hexadecimal hashed value of the QR code | Player |
| Keeps photo of the QRcode | QRCodeViewActivity  |
| Keeps and creates name and visual representation of the QR code based on its hash value | CameraActivity  |
| Keeps a list of comments from users on this QR code | ProfileActivity  |
| Keeps list of users that have scanned this QR code | MapActivity  |
| Keeps score of the QR code |   |
| Keeps geolocation of the QR code |   |

## Player
|Responsibilities| Collaborators |
| ------------- | ------------- |
| Keeps list of collected QR codes | QRCode|
| Keeps username and password identification | ProfileActivity|
| Keeps privacy settings| SettingsActivity|
| Keeps contact information| Login RegistrationActivity|
| Keeps total score of QR codes| |
| Keeps total number of QR codes scanned| |

## QRCodeViewActivity
|Responsibilities| Collaborators |
| ------------- | ------------- |
|Displays name of QR code |QRCode |
|Displays visual representation of QR code |Player |
| Displays photo of associated object or location| |
|Displays geographic location of QR code | |
|Has delete button | |
| Has add comment button| |
| Displays list of comments| |


## CameraActivity
|Responsibilities| Collaborators |
| ------------- | ------------- |
|Scans QR code | QR code|
|Hashes QR code |Player |
|Includes Alert Dialog that asks user whether they want to take photo of surrounding | |
|Includes Alert Dialog that asks user whether they want to include geolocation (maybe?) | |
|Creates new QR code object for user | |
|Takes photo of surroundings | |


## ProfileActivity
|Responsibilities| Collaborators |
| ------------- | ------------- |
|Display username | QRCodeViewActivity|
|Display user’s QR codes in a scrollable list that can be sorted |QRCode |
|Show sum of scores of QR codes | LeaderboardActivity|
|Show total number of QR codes | SettingsActivity|


## MapActivity
|Responsibilities| Collaborators |
| ------------- | ------------- |
|Show geo-locations of nearby QR codes on a map |QRCode |
|Search for nearby QR codes using geo-location |QRCodeViewActivity |


## LeaderboardActivity
|Responsibilities| Collaborators |
| ------------- | ------------- |
|Display ranked list of all players based on score | QRCodeViewActivity|
|Show user’s estimated ranking |ProfileActivity |


## SearchActivity
|Responsibilities| Collaborators |
| ------------- | ------------- |
|Take user input to search for other players |ProfileActivity |
| |LeaderboardActivity |

## LoginRegistrationActivity
|Responsibilities| Collaborators |
| ------------- | ------------- |
|Take user input to register a new player |Player |
|Validate that inputted username and email are unique |(needs a database class?) |
| Take user/device input to login an existing player| |

## SettingsActivity
|Responsibilities| Collaborators |
| ------------- | ------------- |
|Have an option to change privacy settings | Player|
|Allow a user the option to logout |ProfileActivity |
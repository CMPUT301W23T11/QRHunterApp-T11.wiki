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


## QRCodeViewActivity
|Responsibilities| Collaborators |
| ------------- | ------------- |
| | |
| | |
| | |
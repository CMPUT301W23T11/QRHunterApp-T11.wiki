| Date | Description|
| ------------- | ------------- |
| 02/07/2023 | Discussed project part 2 and split roles  |
| 02/09/2023 | Met with Kseniia during lab meeting |
| 02/13/2023 | Met with group on discord to split up work |
| 03/03/2023 | Met online with Mason and discussed project progress |
| 03/09/2023 | Met in person with Mason and discussed progress |
| 03/11/2023 | Met with group in discord to discuss project progress |
| 03/16/2023 | Met with Mason and demoed our project |
| 03/23/2023 | Met with Mason and discussed progress |
| 03/27/2023 | Had a small meeting on discord to discuss what needs to be finished |
| 03/30/2023 | Had our last meeting with Mason to discuss the finishing touches to be added |


***
## 10 February - 16 February
### Meeting date: 

### Notes from the previous meeting (2/17/2023)
- Commit changes to your git branch often (Not to main)
- Can use either activities or fragments, could use activities for each option on the toolbar, or only one activity and multiple fragments
- Must keep track of meeting notes in detail from now own
- Now must keep track of individual team member progress - make notes on what work was done each week and what user story(s) are being worked on
- By the deadline, at least half of the user stories must be complete

### Team member notes:
| Member Name | Description of progress made this week |
| ------------- | ------------- |
| Kristina |Created toolbar and some project fragments |
| Aidan | Fixed Login/Registration layout, added primitive QR scanning|
| Afra | |
| Daniel | Setup Google maps, working on implementation|
| Sarah | Worked on QR code object (point calculation and unique image)|
| Josh | Working on hashfunction|
| Member Name | Description of progress made this week |

### Issues to discuss in upcoming meeting:
Type issue here

***
## 17 February - 23 February READING WEEK
### Meeting date: 

### Team member notes:
| Member Name | Description of progress made this week |
| ------------- | ------------- |
| Kristina | |
| Aidan ||
| Afra | |
| Daniel ||
| Sarah ||
| Josh | |

### Issues to discuss in upcoming meeting:
Type issue here

***

## 24 February - 2 March
### Meeting date: 3/3/2023
- Discussed about trying to set up a dev branch for future use
- Try to appoint people to user stories and can add backlogs of other tasks that need to be done
- Make sure that server connectivity is done by the half-way point

- Will have the next meeting early during lab time, will leave to another room if the demo is going on for too long
- After next week, there will be no more demos so the rest of the meetings will be during lab time

### Team member notes:

| Member Name | Description of progress made this week |
| ------------- | ------------- |
| Kristina |Edited the toolbar function and edited the look of the profile page and sorted Product backlog between PP3 and PP4 - will be editing toolbar function some more to work with the recent merge|
| Aidan | Added prompt for photo of object/location and implemented photo-taking via CameraX. Added photo uploading to firebase; the image file is put in storage, and the image data is stored in a collection on the DB. Created doc comments for those related classes. |
| Afra | |
| Daniel | Got location permissions for google maps and zooms in on current location|
| Sarah | Working on QRcode view dialog, comments, and finished the QR code object's point calculation and unique image (for now)|
| Josh | implemented hashfunction |

### Issues to discuss in upcoming meeting:
1. New meeting time

***

## 3 March - 9 March
### Meeting date: 3/9/23
- See about changing the way the location and pictures are added to the QR Codes collection
- Get rid of the registration screen
- Will continue to have our next meetings during normal lab time
- See about setting QR codes unique based on hash and location 
- Make sure to not procrastinate to have good workflow
 
### Team member notes:
| Member Name | Description of progress made this week |
| ------------- | ------------- |
| Kristina | Updated the toolbar and the colour scheme for the project|
| Aidan | Added prompt for sharing geolocation. Fixed storage access permissions for before and after android 11.0. Added returnToProfile() function to fix bug where user could not immediately add another QR code.|
| Afra | |
| Daniel | Added permission check for location and got the GPS coordinates during when adding a new qr code. Tweaked the map class.|
| Sarah |QRcode view and Comments have been added to the project but are not yet accessible for users. Added uniqueName method to QRCode class (bugged?) Helped fix Login/Registration issue with Afra, currently working on adding photos to the QRcode object in the db and then retrieving them to an image view. Need to write tests soon. 
| Josh | Added location attribute to QRCode class, Added functionality to insert QRCode objects into db, updated insert to include location from Daniel's location API|

### Issues to discuss in upcoming meeting:
Type issue here

***
## 10 March - 16 March

### Small Meeting date: 3/11/23
- Discussed plans for part 3 deadline
- Made changes to product backlog based on what user stories were complete
- Discussed bugs with adding Location
- Discussed reworking the login system

### Meeting date: 3/16/23
 
### Team member notes:
| Member Name | Description of progress made this week |
| ------------- | ------------- |
| Kristina | Added users stats, and fixed small bugs. Edited the storyboard & UI mockup and UML - created a search fragment for future use|
| Aidan | Added image re-sizing for photos uploaded to Firestore.|
| Afra | |
| Daniel | Added searchbar for searching QR codes/locations, fixed permission bugs, part of the uml & javadoc comments|
| Sarah | Made Profile tests (delete test fails always for unknown reason), helped Afra with profile Recyclerview, connected QR view dialog to item click in recyclerview, added comments in QR view, saved photo now displays in qr View, edited calculatePoints() and uniqueName() methods in qrCode, added javadoc comments.| 
| Josh | Added QRCode hash tests, documentation for QRCode class, created classes with attributes and methods for majority of UML class diagram|

### Issues to discuss in upcoming meeting:
1. The way qrCodes are saved for users needs to be reworked in order to implement multiplayer functionalities
***

## 17 March - 23 March
### Meeting date: 3/23/23
 - Make sure to not push to main
 - Have 1 min of setup then 5 min max to demo app during the lab
 - Make sure to update your UML and other stuff
 
### Team member notes:
| Member Name | Description of progress made this week |
| ------------- | ------------- |
| Kristina | Updated users stats to work with new database structure, added search functionality to search fragment. |
| Aidan | UI improvements.|
| Afra | |
| Daniel | Created custom markers and made the markers show on map, able to click and view markers on map.|
| Sarah | Photos are scrollable on qr view, edits to addQR, some QRView changes| 
| Josh | Wrote a function to calculate the distance between 2 points on earth and return if within or outside an input distance threshold |

### Issues to discuss in upcoming meeting:
Type issue here

***
## 24 March - 30 March

### Small Meeting date: 3/27/23
- Discussed plans for part 4 deadline
- decided to try to have all code done by the 1st

### Meeting date: 3/30/23
 - use test coverage to see the amount of unit test coverage you have
 - Good to have about 85% coverage
 
### Team member notes:
| Member Name | Description of progress made this week |
| ------------- | ------------- |
| Kristina | updated search to have working autocomplete, and edited settings to validate inputted email and add lowercase display names to the database |
| Aidan | UI improvements. |
| Afra | |
| Daniel | |
| Sarah |edits to facelist, intent tests, addQR rework| 
| Josh | Adjusted AddQR function to find if hash already exists in db qrcollection and compare distance between each match and the fresh scan to see if it should be treated as an equal case. 
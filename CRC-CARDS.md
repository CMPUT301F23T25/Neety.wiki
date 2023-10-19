
| Class:User |   |
| ------------- | ------------- |
| Responsibilities | Collaborators |
|  Stores user information password and ID | Item  |
|  Logs IN |   |
|  Logs Out |   |
| Add/Delete Items  |  |
| Stores User profile photo|  |


| Class:Items |   |
| ------------- | ------------- |
| Responsibilities | Collaborators |
|  Stores Item details | Tag |
|   Has a tag          | User     |
|                      |Customlist|
|                      |Photgraphs|
||Scan|                 



| Class:Tags |   |
| ------------- | ------------- |
| Responsibilities | Collaborators |
|  Helps in sorting items | Database  |
||Items|




| Class:TaggingItems |   |
| ------------- | ------------- |
| Responsibilities | Collaborators |
|  Helps in tagging the items | tags  |
|Sorting and filtering the items|Items|

| Class:Photograph|   |
| ------------- | ------------- |
| Responsibilities | Collaborators |
| Take photos using the camera  | Items  |
| Attach them to an item|Tags|
|Taking user's profile photo | User|



| Class:Scanner|   |
| ------------- | ------------- |
| Responsibilities | Collaborators |
| Extract serial numbers from images taken by the camera | Photograph  |
| Identify product barcodes from images|Items|
|Retrieve associated product information | Tags|


| Class:Customlist|   |
| ------------- | ------------- |
| Responsibilities | Collaborators |
| Display a list of items | Items  |
| Calculate the total estimated value of displayed items|Database|
| Select,Add and delete Items from the list| Tags|


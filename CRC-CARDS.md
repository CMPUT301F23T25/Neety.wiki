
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



# System Analysis

|   | password reset, admin side     |   |                                            |
|---|--------------------------------|---|--------------------------------------------|
|   | Actions performed by the Admin |   | Responses from the system                  |
| 1 | Select user                    |   |                                            |
| 2 | Press Password Reset Button    |   |                                            |
|   |                                | 3 | Ask for new Password                       |
| 4 | Input password                 |   |                                            |
|   |                                | 5 | Change User password, output confirmation. |


|   | password reset, user side |   |                                                                                         |
|---|---------------------------|---|-----------------------------------------------------------------------------------------|
|   | Actions from the user     |   | Responses from the system                                                               |
| 1 | Select Password Change    |   |                                                                                         |
|   |                           | 2 | Request old password                                                                    |
| 3 | input old password        |   |                                                                                         |
|   |                           | 4 | Confirm Old password. If correct, ask for new password. If incorrect,  reset to step 2. |
| 5 | Input new Password.       |   |                                                                                         |
|   |                           | 6 | Confirm password changed                                                                |

|   | Sort/filter                         |   |                                                                                   |
|---|-------------------------------------|---|-----------------------------------------------------------------------------------|
|   | Actions from the user               |   | Responces from the system                                                         |
| 1 | User selects sort and filter button |   |                                                                                   |
|   |                                     | 2 | Program displays filters and sort options                                         |
| 3 | User selects options                |   |                                                                                   |
|   |                                     | 4 | Return to main screen, displaying only filterd events in the specified sort order |


|    | List Mangement                                                          |   |    |                                                                 |
|----|-------------------------------------------------------------------------|---|----|-----------------------------------------------------------------|
|    | Actions performed by the user                                           |   |    | Responses from System                                           |
|  1 | Click "Manage List"                                                     |   |    |                                                                 |
|    |                                                                         |   |  2 | Display List options                                            |
|    |                                                                         |   |    | View List                                                       |
|    |                                                                         |   |    | Add List                                                        |
|    |                                                                         |   |    | Remove List                                                     |
|    |                                                                         |   |    | Add Sub-List                                                    |
|    |                                                                         |   |    | Move Sub-List                                                   |
|    |                                                                         |   |    |                                                                 |
|  3 | Click "View List", else skip 3&4                                        |   |    |                                                                 |
|    |                                                                         |   |  4 | Display existing Lists :                                        |
|    |                                                                         |   |    | View Sub- Lists                                                 |
|  5 | Click "Add List", else skip 5,6,7 ,8&9                                  |   |    |                                                                 |
|    |                                                                         |   |  6 | Create(Add) List , Exception: Today Overdue Upcoming Completed  |
|    |                                                                         |   |    |                                                                 |
|  7 | Enter List name                                                         |   |    |                                                                 |
|    |                                                                         |   |  8 | Save List  Option to add Sub-List                               |
|    |                                                                         |   |    |                                                                 |
|  8 | Add a title and description for  sub-list                               |   |    |                                                                 |
|    |                                                                         |   |  9 | Save Sub-List                                                   |
| 10 | Click "Remove List"                                                     |   |    |                                                                 |
|    |                                                                         |   | 11 | Display existing the list                                       |
|    |                                                                         |   |    |                                                                 |
| 12 | Select List to be removed  Exception :Today Overdue Upcoming Completed  |   |    |                                                                 |
|    |                                                                         |   | 13 | Remove Lists and save                                           |
| 14 | Click "Add Sub-List"                                                    |   |    |                                                                 |
|    |                                                                         |   | 15 | Choose Parent -List                                             |
|    |                                                                         |   |    |                                                                 |
| 16 | Select Parent List                                                      |   |    |                                                                 |
|    |                                                                         |   |    |                                                                 |
|    |                                                                         |   | 17 | Save Sub-List to Parent List                                    |
|    |                                                                         |   |    |                                                                 |
| 18 | Confirm changes                                                         |   |    |                                                                 |
|    |                                                                         |   |    |                                                                 |
|    |                                                                         |   | 19 | Save all data and exit                                          |







|   | close program         |   |                           |   |
|---|-----------------------|---|---------------------------|---|
|   | actions from the user |   | responses from the system |   |
| 1 | Click "Close Program" |   |                           |   |
|   |                       | 2 | logout active users       |   |
|   |                       | 3 | exit application          |   |
|   |                       |   |                           |   |







| Sort/filter                         |   |                                                                                   |   |   |
|-------------------------------------|---|-----------------------------------------------------------------------------------|---|---|
| Actions from the user               |   | Responces from the system                                                         |   |   |
| User selects sort and filter button |   |                                                                                   |   |   |
|                                     | 2 | Program displays filters and sort options                                         |   |   |
| User selects options                |   |                                                                                   |   |   |
|                                     | 4 | Return to main screen, displaying only filterd events in the specified sort order |   |   |
|                                     |   |                                                                                   |   |   |

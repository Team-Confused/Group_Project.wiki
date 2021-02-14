# System Analysis



![Use Case Diagram](UCDiagram.png "Use Case Diagram.")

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



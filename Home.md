Welcome to the Mindlogger app backend wiki!

See [:books: README](https://github.com/ChildMindInstitute/mindlogger-app-backend/blob/girder/README.rst).

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Features](#features)
	- [Planned features](#planned-features)
- [Access Control](#access-control)
	- [Users](#users)

<!-- /TOC -->

# Features
- Access control
  - determined per User per Activity Set
  - <table>
    <tr><th></th><th>Manager</th><th>Editor</th><th>Viewer</th><th>User</th></tr>
    <tr><th>Add/remove users/viewers</th><td>✓</td><td></td><td></td><td></td></tr>
    <tr><th>Modify app content</th><td></td><td>✓</td><td></td><td></td></tr>
    <tr><th>Select activities</th><td>✓</td><td></td><td></td><td></td></tr>
    <tr><th>Access dashboard</th><td></td><td></td><td>✓</td><td></td></tr>
    </table>
- Encryption: ["All storage volumes on AWS, Azure, and GCP are automatically encrypted."](https://www.mongodb.com/cloud/atlas/faq#security)

## Planned features
- [Respondent/Informant specification](https://github.com/ChildMindInstitute/mindlogger-app-backend/issues/73)
- Users are assigned to groups based on their roles, and these groups are used for access control.
- Users will have the ability to consent or deny requests from other users to see if their account(s) exist.
- Scoring
  - Include score keys and scores in our JSON structure.
  - [Here](https://drive.google.com/open?id=1g6NpE4nkQ5Ja0h_3GzsLHExBVL2NAXuO) is a sample JSON file for the draft creator demo.
  - [Here](https://drive.google.com/open?id=1E1cuZRyZPa32BMnGTXgz0nTZ0hlJVEN7) is a made-up example of a score key I created with the demo for the above questionnaire.
- Make it easy for someone to set up the backend on their own server
- Triggers from server/devices to activities
- Test suite for interaction testing
- Whitelabeling

# Access Control

## Users

In the following diagram, each column is an access-controlled lane, so specific permissions are required to access data in each lane.

[[images/User-access-control-diagram.png|User Access Control lanes]]

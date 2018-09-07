<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

	- [Passwords](#passwords)
		- [Girder password](#girder-password)
		- [Secondary password](#secondary-password)
		- [On device](#on-device)
			- [First use](#first-use)
			- [Options](#options)
			- [Subsequent uses](#subsequent-uses)
			- [Alerts](#alerts)

<!-- /TOC -->

[[/images/Diagram1.png|Server/Device]]

## Passwords

### Girder password

Passwords in Girder [must be at least 6 characters](https://github.com/girder/girder/blob/9b8bfd54aeba75fe1fe6a15a8762d7e226fe1c73/girder/conf/girder.dist.cfg#L66).

### Secondary password

On device, users should be able to set a password specific to that user and device. This password should be allowed to be short (4+ characters) and should never be sent to Girder.

### On device

[Figma wireframe: [[images/FigmaLogins.png]]](https://www.figma.com/proto/KQIzTwPQsZ0C9igMS84GOI/Mindlogger-App-Login-Variations-%28no-PINs%29?node-id=0:1)

#### First use

The first time a user logs in on a device, (s)he must log in with his/her Girder password.

#### Options

- secondary password:
  If the User chooses to set a secondary password, the app should require a password each time it is opened. Either password should allow the User to use Mindlogger.

- require a password without a secondary password:
  If the User logs out, they'll need to enter their primary password to get back in.

- multiple users on one device:
  - If more than one user is logged in on a single device, they should be able to toggle freely between users unless a secondary password is assigned to one or more of them. For users with a secondary password, either of their passwords should let them into their account.

#### Subsequent uses

Each time a user opens the app, one of the following cases will occur.

- Straight to Activities: 1 user, 1 password, 1 Volume
- Straight to Volumes: 1 user, 1 password, 2+ Volumes
- Login: 1 user, 2 passwords |OR| no users logged in (everyone logged out)
- User selector: 2+ users, 1 password each
- User selector + password: 2+ users, 2 passwords for at least 1 of the users

#### Alerts

Alert text should provide minimal information (no volume or activity name in the alert, just something like "[username]: Mindlogger alert!"). When the alert is clicked, the relevant Activity should be opened bypassing the login screen and other navigation screens.

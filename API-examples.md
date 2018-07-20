- [Login/Sign up User](#loginsign-up-user)
	- [login](#login)
	- [sign up](#sign-up)
		- [password supplied](#password-supplied)
		- [no password supplied](#no-password-supplied)
- [Assign user role from admin user, invite user](#assign-user-role-from-admin-user-invite-user)
	- [assign role](#assign-role)
		- [pull all groups and users in an API call](#pull-all-groups-and-users-in-an-api-call)
		- [pull specific groups and users in an API call](#pull-specific-groups-and-users-in-an-api-call)
	- [invite user](#invite-user)
- [CRUD volumes](#crud-volumes)
	- [create volumes](#create-volumes)
	- [read volumes](#read-volumes)
	- [update volumes](#update-volumes)
	- [delete volumes](#delete-volumes)
- [CRUD activities in volume](#crud-activities-in-volume)
	- [create activity](#create-activity)
	- [read activity](#read-activity)
	- [update activity](#update-activity)
	- [delete activity](#delete-activity)
- [CRUD screens in activity](#crud-screens-in-activity)
	- [create screen](#create-screen)
	- [read screen](#read-screen)
	- [update screen](#update-screen)
	- [delete screen](#delete-screen)

In this set of example code blocks, variables may not be assigned on this page or may be assigned in examples earlier on the page.

# Login/Sign up User
## login
```python
import girder_client as gc
girder_connection = gc.GirderClient(
    apiUrl='http://mindlogger-girder-atlas.a4vwd5q7ib.us-east-1.elasticbeanstalk.com/api/v1'
)
girder_connection.authenticate(
    user=username,
    password=password,
    apiKey=apiKey
)
```
## sign up
### password supplied
```python
girder_connection.post(
    "&".join([
        "user?login={}".format(username),
        "email={}".format(email),
        "firstName={}".format(firstname),
        "lastName={}".format(lastname),
        "password='{}'".format(password),
        "admin=false"
    ])
) # create new user
```
### no password supplied
```python
import random
import string
girder_connection.post(
    "&".join([
        "user?login={}".format(username),
        "email={}".format(email),
        "firstName={}".format(firstname),
        "lastName={}".format(lastname),
        "password='{}'".format(
            "".join(
                random.sample(
                    string.printable,
                    28
                )
            )
        ), # random password
        "admin=false"
    ])
) # create new user
girder_connection.put(
    "user/password/temporary?email={}".format(
        email
    )
) # send temporary password
```
# Assign user role from admin user, invite user
## assign role
### pull all groups and users in an API call
```python
role = "Viewers"
groups = girder_connection.get(
    "group"
) # get all groups
role_id = [
    group for group in groups if group['name']==role
][0]["_id"] # get Girder_id for "Viewers" group
users = girder_connection.get("user")
user_id = [
    user for user in users if user['email']==email
][0]["_id"] # get Girder_id for user
girder_connection.post(
    "".join([
        "group/{}".format(role_id),
        "/invitation?userId={}".format(user_id),
        "&quiet=true&force=true"
    ])
)
```
### pull specific groups and users in an API call
```python
role = "Viewers"
role_id = girder_connection.get(
    "group?text={}".format(role)
)[0]["_id"]
user_id = girder_connection.get(
    "user?email={}".format(email)
)[0]["_id"]
girder_connection.post(
    "".join([
        "group/{}".format(role_id),
        "/invitation?userId={}".format(user_id),
        "&quiet=true&force=true"
    ])
)
```
## invite user
```python
girder_connection.post(
    "".join([
        "group/{}".format(role_id),
        "/invitation?userId={}".format(user_id),
        "&quiet=false&force=false"
    ])
)
```
# CRUD volumes
## create volumes
```python
volumes_id = girder_connection.get(
    "collection?text=Volumes"
)[0]["_id"]
girder_connection.post(
    "&".join([
        "folder?name={}".format(volume_name),
        "parentId={}".format(volumes_id),
        "parentType=collection"
    ])
)
```
## read volumes
```python
girder_connection.get(
    "&".join([
        "folder?parentType=folder&parentId={}".format(
            girder_connection.get(
                "&".join([
                    "folder?parentType=collection",
                    "parentId={}".format(volumes_id),
                    "text={}".format(volume_name)
                ])
            )[0]["_id"]
        )
    ])
) # list folders in Volume
```
## update volumes
```python
import json
girder_connection.put(
    "folder/{}".format(
        girder_connection.get(
            "&".join([
                "folder?parentType=collection",
                "parentId={}".format(volumes_id),
                "text={}".format(volume_name)
            ])
        )[0]["_id"]
    ),
    parameters={
        "metadata": json.dumps(
            {'status': 'inactive'}
        )
    }
) # make volume's status inactive
```
## delete volumes
```python
girder_connection.delete(
    "folder/{}".format(
        girder_connection.get(
            "&".join([
                "folder?parentType=collection",
                "parentId={}".format(volumes_id),
                "text={}".format(volume_name)
            ])
        )[0]["_id"]
    )
)
```
# CRUD activities in volume
## create activity
## read activity
## update activity
## delete activity
# CRUD screens in activity
## create screen
## read screen
## update screen
## delete screen
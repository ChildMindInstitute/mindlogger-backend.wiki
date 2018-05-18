# PostgresDB

This section defines the tables in Mindloggers Postgres database and the columns in those tables.

## acts

Mindlogger activities

name|definition|datatype|key|permissible value
-|-|-|-|-
id|primary key|autoint|primary|
title|full name of activity|varchar||
type|kind of activity|varchar||<"survey", "drawing", "voice">
user_id|creator of activity|int|foreign on users.id|
act_data|activity data (mode, frequency, instructions, etc)|object||
created_at|time of creation|datetime||
updated_at|time of last update|datetime||
status|?|varchar||<"active", "inactive">
organization_id|?|int|foreign on organizations.id|

## answers

Mindlogger activity responses

name|definition|datatype|key|permissible value
-|-|-|-|-
id|primary key|autoint|primary|
act_id|activity|int|foreign on acts.id|
user_id|user who performed activity|int|foreign on users.id|
act_data|activity data (mode, frequency, instructions, etc)|object||
answer_data|answer data (response values, timestamps, audio files)|object||
created_at|time of creation|datetime||
updated_at|time of last update|datetime||
platform|operating system on which activity was completed|varchar||<"android", "ios">
score|calculated score if activity has score key|double||

## organizations

???

name|definition|datatype|key|permissible value
-|-|-|-|-
id|primary key|autoint|primary|
name|name of organization|varchar||
industry|industry of organization|varchar||?
address|mailing address of organization|varchar||
country|country of organization|varchar||
phone|telephone number of organization|varchar||
email|email address of organization|varchar||
created_at|time of creation|datetime||
updated_at|time of last update|datetime||
status|?|varchar||<"active", "inactive">

## user_acts

Mindlogger activities assigned to users

name|definition|datatype|key|permissible value
-|-|-|-|-
id|primary key|autoint|primary|
user_id|user|int|foreign on users.id|
act_id|activity assigned to user|int|foreign on acts.id|
created_at|time of creation|datetime||
updated_at|time of last update|datetime||

## users

Mindlogger users

name|definition|datatype|key|permissible value
-|-|-|-|-
id|primary key|autoint|primary|
first_name|given name of user|varchar||
last_name|family name of user|varchar||
email|email address of user|varchar||
password|user password, bcrypt hashed|varchar||
role|user role|varchar||<"user", "admin", "super_admin">
newsletter|?|boolean||
verify_token|?|varchar||
access_token|?|varchar||
created_at|time of creation|datetime||
updated_at|time of last update|datetime||
status|?|varchar||<"active", "inactive">
organization_id|?|int|foreign on organizations.id|
Welcome to the Mindlogger app backend wiki!

The documentation on this page refers to the Girder instance hosted at https://mindlogger-dev.vasegurt.com. The pages [[API examples]], [[Data Dictionary]], [[Roles]], and [[Server ∕ Device]] all document previous versions.

# Girder
For an overview of Girder and its [concepts](https://girder.readthedocs.io/en/stable/user-guide.html#concepts), refer to [_Girder: a data management platform_](https://girder.readthedocs.io/)

Where our instance diverges from vanilla Girder is documented below:

## Users

### Privacy

A new user is visible only to themselves, and, if created by a logged-in user, the user who created that account. Additionally, when a logged-in user creates a new user, the creating user will be visible to the new user. Only the site administrator is publicly visible by default.

### User responses

Under a User, the following hierarchy stores responses to activities:
[[[images/response_format.png|response hierarchy]]](response_format.dia)

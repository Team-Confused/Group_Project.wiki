# Acceptance Tests

## login

## Register

## Create task

## List management

## close program

## logout user

## sort

## Admin password reset

Given: A user account and a logged in admin
When: The admin resets the password.
Then: The user's password is reset to whatever the admin input.

Given: A user account and a logged in admin
When: The admin resets the password.
But: The password is blank
Then: The program asks for a new password.

## User passwort reset

Given: A logged in user
When: the user resets the password
Then: the password is reset to the user's input

Given: A logged in user
When: the user resets the password
But: the password is blank
Then: the system asks for a new password

Given: A logged in user
When: the user resets the password
But: the current password is wrong
Then: the system asks for the correct password

## Search

Given: a list of tasks
When: the user searches for a string
Then: the system displays tasks ordered based on how close they are to the string.

Given: a list of tasks
When: the user searches for a string
But: the string is empty
Then: The system asks for a search term

Given: a list of tasks
When: the user searches for a string
But: the list is empty
Then: The system outputs that the list is empty.

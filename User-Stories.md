# User Stories

## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the `/signup` page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
### Log In
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the log-in form.
    * When I enter invalid data in the log-in form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
### Demo Login
### Log Out

## Songs
### Uploading Songs
### Viewing/Listening To Songs
### Editing Songs
* As a logged in user, I want to be able to edit my posted songs by clicking an Edit button associated with my song post.
  * When I'm on the `/songs/:songid` or `/users/:userid/songs` pages:
    * I can click "Edit" to make permanent changes to the Songs I have posted.
      * So that I can change and update the description of the song.
      * So that I can change and update the image of the song.
      * So that I can reupload the MP3 file of the song.
### Deleting Songs
* As a logged in user, I want to be able to delete my posted songs by clicking a Delete button associated with the specific song.
  * When I'm on the `/songs/:songid` or `/users/:userid/songs` pages:
    * I can click "Delete" to permanently delete a song I have posted. 
      * So that when I no longer want to have a song posted on my account, I can remove it.
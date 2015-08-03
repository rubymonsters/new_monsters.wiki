Welcome to the new_monsters wiki!

# Features of our app to be completed
## Admin section:
:heavy_check_mark: Separate admin from signup area by writing a new signup controller<br>
:heavy_check_mark: Basic authentification (one password for all admin people, no user accounts)<br>
:heavy_check_mark: Notification functionality in admin section (not automatic at first)

### Minor problems:
:heavy_check_mark: fix the html text from the notification-email (has another layout, to see that run: UserMailer.notification_email(user.first).deliver) <br>
:heavy_check_mark: add a new action to the user controller to do the mailing thing <br>

### Index view of signed up aspiring new monsters:
:heavy_check_mark: Get rid of seperate "Show" and "Edit" functions of list entries<br>
:heavy_check_mark: Show date of sign up<br>
:heavy_check_mark: Add table column "already notified"<br>
:heavy_check_mark: Make table entries sortable (e.g. notified or not) <br>

## :heavy_check_mark: Landing page after submitting form <br>

## :heavy_check_mark: Improve email validations <br>

## CSS
* :heavy_check_mark: Corporate design :wink: with artwork from Rebecca(?) <br>

## optionals:
:heavy_check_mark: add an emoji to the button to "send Emails" <br>

# what to do next:
## Connect our mailing thing to the actual mail account (smtp)
* need Sven's input, but otherwise DONE!

## Deploy to heroku
## connect to rubymonstas.org

## optional improvements:
### Mails:
* add a gif to the sent mail (as an attachment) <br>
 DONE for now! 
 TODO: Try to get a gif of a bunch of us dancing with a welcome/heart sign! (if possible) :smiley: <br>

* add a layout to the mails being sent(?) <br>
(what? They already have a layout!)
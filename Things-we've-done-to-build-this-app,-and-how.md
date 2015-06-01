# Generate a scaffold (= a model view controller structure) for the model "user"
The "rails generate scaffold ..." command generates (a lot of) files and adds them to the app's file tree:
## a model
## views
- "new" view
- web form to create a record (in our case: sign up a user) - this gets rendered inside "new"
- index view of all records

## a controller
 
## stylesheets

- ...

# Edit the web form using form helper methods


# Delete a column of the model's database table


# Add a column to the model's database table, set a default value for it


# Add validations for certain web form fields
- use regular expressions to define valid input (--> rubular.com)
- define error messages in case fields (that shouldn't) are left blank or invalid input is given in config/locales/en.yml

# To have seperate admin and sign up areas:
- write a new sign up controller based on the users controller
- define new routes in config/routes.rb
- reuse the web form, adding the new URL

# Add a confirmation page (view) and redirect to it after a new sign-up through the web form
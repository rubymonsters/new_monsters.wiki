# Generate a scaffold (= a model view controller structure) for the model "user"
The "rails generate scaffold ..." command generates (a lot of) files and adds them to the app's file tree, most importantly:

* a (data) model, i.e. a class that inherits from ActiveRecord::Base (`app/models/user.rb`)
* a DB migrations (in `db/migrate/20150323193132_create_users.rb`)
* views (all views are rendered inside a layout that provides the complete structure of an HTML document, see `app/views/layouts`)
  - "new" view (`app/views/users/new.html.erb`)
  - web form to create a record (in our case: sign up a user) - this is rendered inside "new"  (`app/views/users/_form.html.erb`)
  - index view of all records (`app/views/users/index.html.erb`)
  - show view for one record (`app/views/users/show.html.erb`)
  - edit view (`app/views/users/edit.html.erb`), reusing the web form to update a record
* a controller (a class that inherits from ApplicationController) in `app/controllers/users_controller.rb`
* stylesheets in `app/assets/stylesheets/users.scss`
* routes in `config/routes.rb`


# Edit the web form using form helper methods


# Delete a column of the model's database table
- create a migration file through the command line
- run the migration with `rake db:migrate`
- manually delete references to it in other files

# Add a column to the model's database table, set a default value for it
- create a migration file through the command line
- run the migration with `rake db:migrate`

# Add validations for some of the web form fields
- use regular expressions to define valid input (--> rubular.com)
- define error messages in case fields (that shouldn't) are left blank or invalid input is given in config/locales/en.yml

# Get rid of two (in this case) unnecessary views, "Show" and "Edit", by deleting the files and the links to them/ table cells in other views

# Add a column to the index view that shows the date of every sign-up
- because we used `rails generate scaffold`, the table schema automatically includes a column `created_at` that stores the sign-up date and time
- add this manually to the HTML/ERB table in the index view, call inspect on it to turn it into "human readable" form
- add the corresponding table cell and heading in the table head row

# Seperate admin and sign up areas:
- define new routes in config/routes.rb
- write a new sign up controller based on the users controller
- reuse the web form, adding the new URL

# Add a confirmation page (view)
- define a route for this in config/routes.rb
- redirect to it after a new sign-up through the web form (in the signup controller)
Welcome to the happy-tree wiki!

I would like to begin by validating the principles of the usage of a tree for project management.
I don't need to write a specific server for now. I am going to begin with the redmine rest api as a boot server.

I will write a simple reusable plugin for my first tests.

Install redmine.
For my test I don't need a real dbserver
in database.yml I just configure a sqlite db:
```
production:
    adapter: sqlite3
    database : redmine
    dbfile: db/redmine.db # not sure if it is needed...
```

How to create a redmine plugin?
http://www.redmine.org/projects/redmine/wiki/FrPlugin_Tutorial 

export RAILS_ENV="production" 
rails generate redmine_plugin happy_tree

edit plugins/happy_tree/init.rb

restart application and go and check plugin detection in admin/plugins section.

generate a controller:
rails generate redmine_plugin_controller <plugin_name> <controller_name> [<actions>]
rails generate redmine_plugin_controller happy_tree happy_tree index


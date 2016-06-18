# Generate

Initialize the repo:
```shell
# From something
git init
git remote add origin https://github.com/adjivas/site-ref.git
git pull origin master

bundle install
bundle update

# From nothing
rails new ref && cd ref
git init
git remote add origin https://github.com/adjivas/site-ref.git

bundle install
bundle update
```

Generate the *site-ref*:
```shell
rails generate scaffold Departement name:string
rails generate scaffold Diagnostic name:string description:text help:string adult:integer duration:date diagnostic:references departement:references
rails generate scaffold User is_admin:boolean link:string gender:integer birthdate:date patient:integer begin:date end:date info_research:boolean email_research:boolean departement:references diagnostic:references
rails generate scaffold Language name:string
rails generate scaffold Juridical name:string
rails generate scaffold Structure name:string juridical:references description:string address:string longitude:float latitude:float email:string phone:string link:string departement:references published:date message:text reply:text user:references admin:references approved:integer
rails generate scaffold Paper name:string link:string description:string from:date language:references diagnostic:references published:date message:text reply:text user:references admin:references approved:integer
rails generate scaffold Project name:string link:string description:string from:date logo:text published:date message:text reply:text user:references admin:references approved:integer

rake db:migrate
```

### Map
```shell
curl -L https://raw.githubusercontent.com/adjivas/site-ref/generate/Gemfile > Gemfile
curl -L https://raw.githubusercontent.com/adjivas/site-ref/generate/app/assets/javascripts/application.js > app/assets/javascripts/application.js
curl -L https://raw.githubusercontent.com/adjivas/site-ref/generate/app/views/structures/index.html.erb > app/views/structures/index.html.erb
curl -L https://raw.githubusercontent.com/adjivas/site-ref/generate/app/controllers/structures_controller.rb > app/controllers/structures_controller.rb
curl -L https://raw.githubusercontent.com/adjivas/site-ref/generate/app/models/structure.rb  > app/models/structure.rb
curl -L https://raw.githubusercontent.com/jashkenas/underscore/master/underscore.js > vendor/assets/javascripts/underscore.js

bundle install
rails g gmaps4rails:copy_js
rails g gmaps4rails:copy_coffee
```

### Author
```shell
rails g controller Authorrails g controller Author
```
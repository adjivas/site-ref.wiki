# Generate

Initialize the repo:
```shell
git init
git remote add origin https://github.com/adjivas/site-ref.git

bundle install
bundle update
```

Generate the *site-ref*:
```shell
rails generate scaffold Departement name:string
rails generate scaffold Diagnostic name:string description:text help:string adult:integer duration:date diagnostic:references departement:references
rails generate scaffold User link:string patient:integer gender:integer birthdate:date begin:date end:date departement:references diagnostic:references
rails generate scaffold Language name:string
rails generate scaffold Proposition published:date message:text reply:text user:references approved:integer
rails generate scaffold Juridical name:string
rails generate scaffold Structure name:string juridical:references description:string address:string longitude:float latitude:float email:string phone:string link:references departement:references proposition:references
rails generate scaffold Paper name:string description:string published:date language:references diagnostic:references proposition:references
rails generate scaffold Usability name:string
rails generate scaffold Author name:string email:string link:string
rails generate scaffold Relation name:string
rails generate scaffold Project name:string author:references link link:string notation:integer interoperable:integer customizable:integer relation:references usability:references proposition:references

rake db:migrate
```
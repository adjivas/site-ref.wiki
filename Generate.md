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

Generates the *site-ref*:
```shell
rails generate scaffold Departement name:string
rails generate scaffold Diagnostic name:string description:text help:string adult:integer duration:date diagnostic:references departement:references
rails generate scaffold User is_admin:boolean link:string gender:integer birthdate:date begin:date end:date info_research:boolean email_research:boolean departement:references diagnostic:references
rails generate scaffold Language name:string
rails generate scaffold Juridical name:string
rails generate scaffold Structure name:string juridical:references description:string address:string longitude:float latitude:float email:string phone:string link:string departement:references published:date message:text reply:text user:references admin:references approved:integer
rails generate scaffold Paper name:string link:string description:string from:date language:references diagnostic:references published:date message:text reply:text user:references admin:references approved:integer
rails generate scaffold Project name:string link:string description:string from:date logo:text published:date message:text reply:text user:references admin:references approved:integer

rake db:migrate
```

### Map
Removes lines 7 and 8 from Gemfile:
```
# Use sqlite3 as the database for Active Record
gem 'sqlite3'
```

Adds to end of Gemfile:
```gemfile
group :development, :test do
  # Call 'byebug' anywhere in the code to stop execution and get a debugger console
  gem 'byebug'
end

group :development do
  # Use sqlite3 as the database for Active Record
  gem 'sqlite3'

  # Access an IRB console on exception pages or by using <%= console %> in views
  gem 'web-console', '~> 2.0'

  # Spring speeds up development by keeping your application running in the background. Read more: https://github.com/rails/spring
  gem 'spring'
end

gem 'geocoder'
gem 'gmaps4rails'

gem 'devise'
gem 'activeadmin', github: 'activeadmin'

group :production do
  gem 'pg'
  gem 'rails_12factor'
end
```

Adds between lines 15-16 to file: app/assets/javascripts/application.js
```js
//= require turbolinks
...
//= require underscore
//= require gmaps/google
...
//= require_tree .
```

Adds between line 51-52 to file: app/views/structures/index.html.erb
```html
<table>
...
<br>

<div style='width: 800px;'>
		<div id="map" style='width: 800px; height: 400px;'></div>
</div>

<br>

<script type="text/javascript">
handler = Gmaps.build('Google');
handler.buildMap({
	provider: {
		disableDefaultUI: true
			// pass in other Google Maps API options here
	},
	internal: {
		id: 'map'
	}
},
function(){
	markers = handler.addMarkers(<%=raw @hash.to_json %>);
	handler.bounds.extendWith(markers);
	handler.fitMapToBounds();
}
);
</script>
...
<br>
```

Replaces lines 6-8 to file: app/controllers/structures_controller.rb
```ruby
<==
  # GET /structures
  # GET /structures.json
  def index
    @structures = Structure.all
  end
===
  # GET /structures
  # GET /structures.json
  def index
    @structures = Structure.all
    @hash = Gmaps4rails.build_markers(@structures) do |structure, marker|
      marker.lat structure.latitude
      marker.lng structure.longitude
    end
  end
==>
```

Adds between lines 5-6 to file: app/models/structure.rb
```ruby
  belongs_to :admin
...
  geocoded_by :address
  after_validation :geocode
...
end
```

Creates file *underscore.js* to: vendor/assets/javascripts/underscore.js
```shell
curl -L https://raw.githubusercontent.com/jashkenas/underscore/master/underscore.js > vendor/assets/javascripts/underscore.js

bundle install
rails g gmaps4rails:copy_js
rails g gmaps4rails:copy_coffee
```
### Author
```shell
rails g controller Authorrails g controller Author
```

### Data
Adds CSV file to: db/structures.csv
```shell
curl -L https://raw.githubusercontent.com/adjivas/site-ref/autism/db/structures.csv > db/structures.csv
```

Creates file lib/tasks/init_structures.rake
```ruby
#lib/tasks/import.rake
require 'csv'

# rake import
desc "Imports a CSV file into an Structure table"
task :import, [:filename] => :environment do
    CSV.foreach('db/structures.csv', :headers => true) do |row|
        c = Structure.new()
        c.name = row['name']
        c.juridical_id = row['juridical_id']
        c.description = row['description']
        c.address = row['address']
        c.longitude = row['longitude']
        c.latitude = row['latitude']
        c.email = row['email']
        c.phone = row['phone']
        c.link = row['link']
        c.approved = true
        c.save
    end
end
```

### Authentification
```shell
rails generate devise:install
```

Adds before line 38 this text to file: config/environments/development.rb
```
  config.action_mailer.default_url_options = { host: 'localhost', port: 3000 }
...
end
```

Uncomments line 28 *home#index* to file: config/routes.rb
```ruby
# You can have the root of your site routed with "root"
root 'users#index'
```

Adds before line 11 to file: app/views/layouts/application.html.erb
```
<body>
...
       <p class="notice"><%= notice %></p>
       <p class="alert"><%= alert %></p>
...
<%= yield %>
</body>
```

file: app/views/users/index.html.erb
```
  <tr>
      <th>Email</th>

   <tr>
        <td><%= user.email %></td>
```

Generates view *devise*:
```shell
rails generate devise:views
rails generate devise USER

rake db:migrate
```

#### Authentification - menu

Replaces to line 239 to file: config/initializers/devise.rb
```ruby
config.sign_out_via = :delete
...
config.sign_out_via = :get
```
Adds button disconnect before line 13 to file: app/views/layouts/application.html.erb
```ruby
       <% if user_signed_in? %>
         <a href="users/sign_out">sign out</a>
       <% else %>
         <a href="users/sign_in">sign in</a>
       <% end %>
...
<%= yield %>
```

### Limit 
#### Departement only for admin:
Adds condition to line 12 to file: app/views/departements/index.html.erb
```ruby
<% @departements.each do |departement| %>
      <%= if current_user.is_admin ? %>
        <tr>
          <td><%= departement.name %></td>
          <td><%= link_to 'Show', departement %></td>
          <td><%= link_to 'Edit', edit_departement_path(departement) %></td>
          <td><%= link_to 'Destroy', departement, method: :delete, data: { confirm: 'Are you sure?' } %></td>
        </tr>
      <%= else redirect_to_front %>
      <%= end %>
    <% end %>
```

#### Structure limited for user:
Adds condition at line 29 to file: app/views/structures/index.html.erb
```ruby
    <% @structures.each do |structure| %>
      <%= if current_user.is_admin ?
          or structure.approved == 1 %>
        <tr>
        <td><%= structure.name %></td>
        <td><%= structure.juridical %></td>
        <td><%= structure.description %></td>
        <td><%= structure.address %></td>
        <td><%= structure.longitude %></td>
        <td><%= structure.latitude %></td>
        <td><%= structure.email %></td>
        <td><%= structure.phone %></td>
        <td><%= structure.link %></td>
        <td><%= structure.departement %></td>
        <td><%= structure.published %></td>
        <td><%= structure.message %></td>
        <td><%= structure.reply %></td>
        <td><%= structure.user %></td>
        <td><%= structure.admin %></td>
        <td><%= structure.approved %></td>
        <%= if current_user.is_admin ? %>
        <td><%= link_to 'Show', structure %></td>
        <td><%= link_to 'Edit', edit_structure_path(structure) %></td>
        <td><%= link_to 'Destroy', structure, method: :delete, data: { confirm: 'Are you sure?' } %></td>
         <%= end %>
        </tr>
      <% end %>
    <% end %>
```
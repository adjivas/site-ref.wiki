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

adds between lines 15-16 to file: app/assets/javascripts/application.js
```js
//= require turbolinks
...
//= require underscore
//= require gmaps/google
...
//= require_tree .
```

adds between line 51-52 to file: app/views/structures/index.html.erb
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

replaces lines 6-8 to file: app/controllers/structures_controller.rb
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

adds between lines 5-6 to file: app/models/structure.rb
```ruby
  belongs_to :admin
...
  geocoded_by :address
  after_validation :geocode
...
end
```

creates file *underscore.js* to: vendor/assets/javascripts/underscore.js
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
# Generate

Initialize the repo:
```shell
git init
git remote add origin https://github.com/adjivas/site-ref.git
git pull

bundle install
bundle update
```

Generate the *site-ref*:
```shell
rails generate scaffold Departement name:string
rails generate scaffold Diagnostic name:string description:text help:string adult:integer duration:date diagnostic:references departement:references
rails generate scaffold User link:string gender:integer birthdate:date patient:integer begin:date end:date info_research:boolean email_research:boolean departement:references diagnostic:references
rails generate scaffold Language name:string
rails generate scaffold Proposition published:date message:text reply:text user:references approved:integer
rails generate scaffold Juridical name:string
rails generate scaffold Structure name:string juridical:references description:string address:string longitude:float latitude:float email:string phone:string link:references departement:references proposition:references
rails generate scaffold Paper name:string description:string published:date language:references diagnostic:references proposition:references
rails generate scaffold Project name:string link:string description:string published:date logo:text proposition:references

rake db:migrate
```

### Gemfile
```
echo -e "source 'https://rubygems.org'\n\
\n\
\n\
# Bundle edge Rails instead: gem 'rails', github: 'rails/rails'\n\
gem 'rails', '4.2.6'\n\
# Use SCSS for stylesheets\n\
gem 'sass-rails', '~> 5.0'\n\
# Use Uglifier as compressor for JavaScript assets\n\
gem 'uglifier', '>= 1.3.0'\n\
# Use CoffeeScript for .coffee assets and views\n\
gem 'coffee-rails', '~> 4.1.0'\n\
# See https://github.com/rails/execjs#readme for more supported runtimes\n\
# gem 'therubyracer', platforms: :ruby\n\
\n\
# Use jquery as the JavaScript library
gem 'jquery-rails'\n\
# Turbolinks makes following links in your web application faster. Read more: https://github.com/rails/turbolinks\n\
gem 'turbolinks'\n\
# Build JSON APIs with ease. Read more: https://github.com/rails/jbuilder\n\
gem 'jbuilder', '~> 2.0'\n\
# bundle exec rake doc:rails generates the API under doc/api.\n\
gem 'sdoc', '~> 0.4.0', group: :doc\n\
\n\
# Use ActiveModel has_secure_password\n\
# gem 'bcrypt', '~> 3.1.7'\n\
\n\
# Use Unicorn as the app server\n\
# gem 'unicorn'\n\
\n\
# Use Capistrano for deployment\n\
# gem 'capistrano-rails', group: :development\n\
\n\
group :development, :test do\n\
  # Call 'byebug' anywhere in the code to stop execution and get a debugger console\n\
  gem 'byebug'\n\
end\n\
\n\
group :development do\n\
  # Use sqlite3 as the database for Active Record\n\
  gem 'sqlite3'\n\
\n\
  # Access an IRB console on exception pages or by using <%= console %> in views\n\
  gem 'web-console', '~> 2.0'\n\
\n\
  # Spring speeds up development by keeping your application running in the background. Read more: https://github.com/rails/spring\n\
  gem 'spring'\n\
end\n\
\n\
gem 'geocoder'\n\
gem 'gmaps4rails'\n\
\n\
gem 'devise'\n\
gem 'activeadmin', github: 'activeadmin'\n\" > Gemfile
```

### Map
```shell
gem install geocoder
gem install gmaps4rails

# Gemfile
echo "gem 'geocoder'" >> Gemfile
echo "gem 'gmaps4rails'" >> Gemfile

bundle install

# app/assets/javascripts/application.js
echo -e '$d\nw\nq'| ed app/assets/javascripts/application.js
echo -e '$d\nw\nq'| ed app/assets/javascripts/application.js
echo "//= require underscore" >> app/assets/javascripts/application.js
echo "//= require gmaps/google" >> app/assets/javascripts/application.js
echo "//= require_tree ." >> app/assets/javascripts/application.js

# app/models/structure.rb
echo -e '$d\nw\nq'| ed app/models/structure.rb
echo "  geocoded_by :address" >> app/models/structure.rb
echo "  after_validation :geocode" >> app/models/structure.rb
echo "end" >> app/models/structure.rb

# app/controllers/structures_controller.rb
echo "class StructuresController < InheritedResources::Base\n\
\n\
#  actions :show, :new, :create\n\
\n\
  def index\n\
    @structures = Structure.all\n\
    @hash = Gmaps4rails.build_markers(@structures) do |structure, marker|\n\
      marker.lat structure.latitude\n\
      marker.lng structure.longitude\n\
    end\n\
  end\n\
\n\
  private\n\
\n\
    def structure_params\n\
      params.require(:structure).permit(:name, :juridical_id, :description, :address, :longitude, :latitude, :email, :phone, :link_id, :departement_id, :proposition_id)\n\
    end\n\
\n\
end\n\
\n\" > app/controllers/structures_controller.rb

# app/views/structures/index.html.erb
echo -e "<script src=\"//maps.google.com/maps/api/js?v=3.23&sensor=false&client=&key=&libraries=geometry&language=&hl=&region=\"></script>\n\
<script src=\"//cdn.rawgit.com/mahnunchik/markerclustererplus/master/dist/markerclusterer.min.js\"></script>\n\
<script src='//cdn.rawgit.com/printercu/google\-maps-utility\-library\-v3\-read\-only/master/infobox/src/infobox_packed.js' type='text/javascript'></script> <\!\-\- only if you need custom infoboxes \-\->\n\
\n\
<p id=\"notice\"><%= notice %></p>\n\
\n\
<h1>Listing Structures</h1>\n\
\n\
<table>\n\
 <thead>\n\
   <tr>\n\
     <th>Name</th>\n\
     <th>Juridical</th>\n\
     <th>Description</th>\n\
     <th>Address</th>\n\
     <th>Longitude</th>\n\
     <th>Latitude</th>\n\
     <th>Email</th>\n\
     <th>Phone</th>\n\
     <th>Link</th>\n\
     <th>Departement</th>\n\
     <th>Proposition</th>\n\
     <th colspan=\"3\"></th>\n\
   </tr>\n\
 </thead>\n\
\n\
 <tbody>\n\
   <% @structures.each do |structure| %>\n\
     <tr>\n\
       <td><%= structure.name %></td>\n\
       <td><%= structure.juridical %></td>\n\
       <td><%= structure.description %></td>\n\
       <td><%= structure.address %></td>\n\
       <td><%= structure.longitude %></td>\n\
       <td><%= structure.latitude %></td>\n\
       <td><%= structure.email %></td>\n\
       <td><%= structure.phone %></td>\n\
       <td><%= structure.link %></td>\n\
       <td><%= structure.departement %></td>\n\
       <td><%= structure.proposition %></td>\n\
       <td><%= link_to 'Show', structure %></td>\n\
       <td><%= link_to 'Edit', edit_structure_path(structure) %></td>\n\
       <td><%= link_to 'Destroy', structure, method: :delete, data: { confirm: 'Are you sure?' } %></td>\n\
     </tr>\n\
   <% end %>\n\
 </tbody>\n\
</table>\n\
\n\
<br>\n\
\n\
<div style='width: 800px;'>\n\
 <div id=\"map\" style='width: 800px; height: 400px;'></div>\n\
</div>\n\
\n\
<br>\n\
\n\
<script type=\"text/javascript\">\n\
 handler = Gmaps.build('Google');\n\
 handler.buildMap({\n\
 provider: {\n\
 disableDefaultUI: true\n\
 // pass in other Google Maps API options here\n\
 },\n\
 internal: {\n\
 id: 'map'\n\
 }\n\
 },\n\
 function(){\n\
 markers = handler.addMarkers(<%=raw @hash.to_json %>);\n\
 handler.bounds.extendWith(markers);\n\
 handler.fitMapToBounds();\n\
 }\n\
 );\n\
</script>\n\
\n\
<br>\n\
\n\
<%= link_to 'New Structure', new_structure_path %>" > app/views/structures/index.html.erb
```
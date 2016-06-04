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
rails generate scaffold User link:string gender:integer birthdate:date patient:integer begin:date end:date info_research:bool email_research:bool departement:references diagnostic:references
rails generate scaffold Language name:string
rails generate scaffold Proposition published:date message:text reply:text user:references approved:integer
rails generate scaffold Juridical name:string
rails generate scaffold Structure name:string juridical:references description:string address:string longitude:float latitude:float email:string phone:string link:references departement:references proposition:references
rails generate scaffold Paper name:string description:string published:date language:references diagnostic:references proposition:references
rails generate scaffold Project name:string link:string description:string published:date logo:text proposition:references

rake db:migrate
```

### Map
```shell
gem install geocoder
gem install gmaps4rails

bundle install

# Genfile
gem 'geocoder'
gem 'gmaps4rails'

# app/assets/javascripts/application.js
echo -e '$d\nw\nq'| ed application.js
echo -e '$d\nw\nq'| ed application.js
echo "//= require underscore" >> app/assets/javascripts/application.js
echo "//= require gmaps/google" >> app/assets/javascripts/application.js
echo "//= require_tree ." >> app/assets/javascripts/application.js

# app/models/structure.rb
echo -e '$d\nw\nq'| ed app/models/structure.rb
echo "  geocoded_by :address" >> app/models/structure.rb
echo "  after_validation :geocode" >> app/models/structure.rb
echo "end" >> app/models/structure.rb

# app/controllers/structures_controller.rb
echo -e "class StructuresController < InheritedResources::Base\n\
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
\n\

# app/views/structures/index.html.erb
```
##### How to use:
Replaces the *app/views/{page}/_form.html* like:
```ruby
<%= f.text_field :{page}_id %>
...
<%= f.collection_select :{page}_id, {Page}.order(:name), :id, :name, include_blank: true %>
```

#### Where there is was used
* Paper
 * Language (name)
 * Diagnostic (name)
* Structure
 * Juridical (name)
 * Departement (name)
* User
 * Departement (name)
 * Diagnostic (name)
* Diagnostic
 * Departement (name)
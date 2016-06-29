Adds to *User*'s table an field named elacombe:text for save User's data from "parcours"
```shell
rails generate migration add_elacombe_to_users elacombe:text
```

Changes to **
```shell
rails generate migration change_data_type_for_project
```

```rail
class ChangeDataTypeForProject < ActiveRecord::Migration
  def self.up
    change_table :projects do |t|
      t.change :approved, :boolean
    end
  end
  def self.down
    change_table :projects do |t|
      t.change :approved, :integer
    end
  end
end
```

```shell
rake db:migrate
```
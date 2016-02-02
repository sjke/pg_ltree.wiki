PgLtree 1.0 works with Rails 4.0 onwards. You can add it to your Gemfile with:

```ruby
gem 'pg_ltree'
```

Run the bundle command to install it.

After you install PgLtree and add it to your Gemfile, you need to create migration:

```ruby
class MyModel < ActiveRecord::Migration
  def change
    enable_extension 'ltree'
    add_column :my_model, :path, :ltree
    add_index :my_model, :path, using: :gist
  end
end
```

Run migrations:

    $ bundle exec rake db:migrate

Add a method call 'ltree' into you model:

```ruby
class MyModel < ActiveRecord::Base
   ltree :path
end
```
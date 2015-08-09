I think some time you can meet the situation when ltree column didn't uniq with table (for example: you have a composite unique key (type and path).
In such a case,  work with the tree turns in the hell.

To solve this problem has been developed this functionality:

## Use:
### Without the module
```ruby
class MyModel < ActiveRecord::Base

  ltree :path
end
```

```ruby
MyModel.last.leaves #=> Read all leaves for the path (but path can't uniq).
```
For fix this problem to need use:
```ruby
MyModel.last.leaves.where(type: :home) #=> Read all leaves for the path and type
```

So... I think this hard.

### With the module
```ruby
class MyModel < ActiveRecord::Base
  extend PgLtree::ScopedFor

  ltree :path
  ltree_scoped_for :type
end
```

After this change, all query will be scoped by type and you can use it as simplify call:
```ruby
MyModel.last.leaves #=> Read all leaves for the path and type
```
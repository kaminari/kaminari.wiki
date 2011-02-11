## Don't forget to add an order scope
Kaminari internally uses AR's limit and offset. That means, uses limit and offset clause on SQL query. So, be sure to chain with an order scope. For those of you who aren't sure what I mean, the following document clearly explains you the reason.
[http://www.postgresql.org/docs/9.0/static/sql-select.html#SQL-LIMIT ](http://www.postgresql.org/docs/9.0/static/sql-select.html#SQL-LIMIT )
> When using LIMIT, it is a good idea to use an ORDER BY clause that constrains the result rows into a unique order. Otherwise you will get an unpredictable subset of the query's rows — you might be asking for the tenth through twentieth rows, but tenth through twentieth in what ordering? You don't know what ordering unless you specify ORDER BY.

As Kaminari's paginating scope is just an ordinal AR scope, you can do that in quite natural way.
```ruby
Book.order('published_at').page(3).per(10)
```

Of course default_scope works great with Kaminari for this purpose.
```ruby
class Book < ActiveRecord::Base
  default_scope order('published_at')
end
```

## Specifying default per_page
Since version 0.9.6, you can specify default per_page value per each model using a declarative DSL method "paginates_per".
```ruby
class Book < ActiveRecord::Base
  paginates_per 50
end
```

## AR::Base#all is not a scope!
As AR::Base#all returns an Array unlike DM, you can not do this:
```ruby
User.all.page 2
NoMethodError: undefined method `page' for #<Array:0x1017a9e80>
```

Let me tell you once again, AR::Base#all returns an Array. This is an FAQ, but not my fault!

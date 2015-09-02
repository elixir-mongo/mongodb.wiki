Regex
===

```elixir
MongoPool.find("collection", %{"field" => %BSON.Regex{pattern: "AbC", options: "i"}})
```
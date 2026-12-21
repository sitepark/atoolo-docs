# Config

This bundle comes with a custom config: `config/package/atoolo_graphql.yaml`. 
Usually, it will be created automatically during installation by a symfony flex recipe.

Here's an example config:

```yaml
# config/package/atoolo_graphql.yaml
atoolo_graphql:
    graphql_query_dirs:
        - '%kernel.project_dir%/src/resources/graphql/queries'
    max_limit: 100
```

## Configuration reference

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `graphql_query_dirs` | `array` | `[]` | A list of directories to scan for `.graphql` files. |
| `max_limit` | `int` | `100` | Upper bound for the `limit` of `search`, `suggest`, `moreLikeThis` and `searchEvents`. A larger `limit` is reduced to this value. Raise it if a project needs more results per request. |

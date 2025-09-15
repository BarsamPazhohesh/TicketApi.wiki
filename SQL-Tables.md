# Add new SQL table

## Adding `new table` steps
For adding a new table, you should do:

1. Add the `schema` of the table in `/db/{table name}/schema.sql`
> This is for SQLc so it should have its syntax.

2. Create migration file on up and down. Run this command:

``` bash
migrate create -ext sql -dir cmd/mingrate/migrations -seq create_[table name]_table
```

3. Add `schema` to `/cmd/migrate/migrations/{file name}.sql`
> You can add any insert queries here too.

## Migration `up`, `down`, `downall`
You can bring up and down your migrations with following commands:

``` bash
go run ./cmd/migrate/main.go up
```
> Bring up all migrated tables 

``` bash
go run ./cmd/migrate/main.go down
```
> Bring down each migration one by one (base on their order in creation which you can find in its file name).

``` bash
go run ./cmd/migrate/main.go downall
```
> Bring down all migrated tables all at once.

# Add new SQL query
## Adding `new query` steps
For adding a new query, you should do:

1. Add the `query` that you want in `/db/{its table name}/`queries.sql`
> This is for SQLc so it should have its syntax.

## Generate `Golang` code from query

1. Update the `sqlc.yaml` file for your new queries:
``` bash
- schema: "db/{Table name}/schema.sql"
    queries: "db/{Table name}/queries.sql"
    engine: "sqlite"
    gen:
      go:
        package: "{Table name}"
        out: "internal/db/{Table name"
```
> Add this to under `sql:` like.

2. Run the SQLc command in the root directory:

``` bash
sqlc generate
```

## Add the table `repository`
1. Add your table repository file to `internal/repository/{Table name}_repository.go`
> Add your table `struct`: `{Table name} struct`

> Add `New Function` of your repository: `New{Table name}Repository` function

> Add your needed functions for your repository like selecting, adding, & etc.

2. Add the new repository to the `app_repositories.go` file.
> Add your `{Table name}Repository` to the `AppRepositories` struct 

> Add your `New{Table name}Repository` function to the `NewRepositories` function
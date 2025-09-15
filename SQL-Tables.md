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
Run the SQLc command in the root directory:

``` bash
sqlc generate
```

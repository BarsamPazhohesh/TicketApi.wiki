# Add new handler steps

### 1. create handler file in `internal/handler/{File Name}.go`
> Add `struct` 

> Add `New` function

> Add your functions

### 2. Add the `struct` to the app handler file
> Add your `...Handler` to `AppHandlers`
 
> Add your `New...Handler` to `NewAppHandler`

### 3. Add the new route to `cmd/api/routes.go`
> Inside your version group, add the EndPoint that you want.
 
> It should have: `Api version`, `Http method type`, `Route`, `Your new handler`
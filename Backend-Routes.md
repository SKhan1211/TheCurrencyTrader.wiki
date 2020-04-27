# Backend Routes - 

## HTML
* `GET /` - Static Root Page
* `GET /graphql` - GraphiQL query/mutation testing

## GraphQL API Endpoints 

### Queries

### `users`
* `getUsers()` - get all users
* `getUser(id)` - get user with input id
* `getUserByUsername(username)` - get user with input username
* `getUserByEmail(email) - get user with input email

### Mutations

### `users`
* `saveUser({ email, username, password, first_name, last_name, is_verified })` - save a new user
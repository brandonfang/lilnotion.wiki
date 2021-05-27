## HTML 

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

- `GET /api/users` - returns the user information for a search
- `POST /api/users` - sign up

### `sessions`

- `POST /api/session` - Sign in
- `DELETE /api/session` - Sign out

### `blocks`

- `GET /api/blocks` - Return relevant blocks
- `GET /api/blocks/:id` - Return a block
- `POST /api/blocks` - Create a block
- `PATCH /api/blocks/:id` - Edit a block
- `DELETE /api/blocks/:id` - Delete a block (and its children blocks)

### `images`

- `GET /api/images/:id` - Return an image
- `POST /api/images` - Create an image
- `PATCH /api/images/:id` - Edit an image
- `DELETE /api/images/:id` - Delete an image

### `comments`

- `POST /api/comments` - Create a comment
- `GET /api/comments/:id` - Return a comment
- `PATCH /api/comments/:id` - Edit a comment
- `DELETE /api/comments/:id` - Delete (resolve) a comment (and its children comments)










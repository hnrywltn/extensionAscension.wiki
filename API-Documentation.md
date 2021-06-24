# API-Routes
> This web app uses the following API routes to dynamically delete comments and products.

## Products
* A logged in user may delete one of their own Products, removing it from the list of visible Products without causing a refresh/redirect.
  * `DELETE /products/:id/`
## Comments
* * A logged in user may delete one of their own Comments, removing it from the list of visible Comments without causing a refresh/redirect.
  * `DELETE /comments/:id/`



```could add voting implementation here also```
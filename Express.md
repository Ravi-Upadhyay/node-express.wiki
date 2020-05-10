# Express

This wiki is part of tutorial about Express, which is a light weight unoppinionated framework of NodeJS.
___

## Index

- important concepts
  - express()
  - middleware functions in express
- Notes
  - Starting with express
  - Serving static files

___

## Important concepts

- **express():**
  
  - Creates an Express application. Top level function exported by express module.
  - A wide spread convention is to create app `const app = express()`

- **Middleware functions:**
  
  -

___

## Notes

- **Starting with express:**

  - `app.get('route', 'callback')` method calls given callback if given route has been called. Callback will have access to the `request` and `response`.

- **Serving static files:**

  - `app.use()` used to mount specified middleware function(s) at specified path.


___

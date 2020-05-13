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
  - POST using express

___

## Important concepts

- **express():**
  
  - Creates an Express application. Top level function exported by express module.
  - A wide spread convention is to create app `const app = express()`

- **Middleware functions:**
  
  - `app.use()` is a way to use middleware functions.
  - `express.static(rootPath)` is necessary to work with sending files.
  - `bodyParser.urlencoded({config})` another important one to work with forms and posting data.

___

## Notes

- **Starting with express:**

  - `app.get('route', 'callback')` method calls given callback if given route has been called. Callback will have access to the `request` and `response`.

- **Serving static files:**

  - `app.use()` used to mount specified middleware function(s) at specified path.
  - Setting up static path is must while using `res.sendFile()` method.

- **POST using express:**

  - `body-parser` module is important for parsing POST like situation.

- **Validation using joi**

  - `joi` is a external module which can be used to validate the incoming data.
  - `joi` let's you create a `schema/blue print` of the data you are expecting and then you can compare it with incoming data.


___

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
  - Validation using Joi
  - Dynamic templating using EJS
  - What is middleware
  - What is express router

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

- **Dynamic templating using EJS**

  - To work with dyamic templates/views first we need to set the view engine `app.set('view engine', 'ejs')`.
  - To send response use `res.render('view-file-name', dataObject-to-send-to-view)`
  - Please note we do need to provide the complete path of view to the render function. Express automatically looks into views directory is your application folder.
  - For dynamic views `file-name.ejs` can be created. which can have expressions and dynamic html content
    - Expressions can be written as: `<% if(data.loggedIn) { %>`. This is expression and will not be send to output.
    - HTML content as: `<h3> You are logged in as: <%= data.userName %> </h3>`. This will be sent as output. Starting with `<%=`.

- **What is middleware**

  - Middleware is something which sits between user request and server itself
  - `app.use(middlewareFunction)` can be used to register a particular middlewareFunction, One can write their own middleware function.
  - middlewareFunction always takes three arguments `middlewareFunciton(req, res, next)` and `next` is a callback function which must be called within the body of middlewareFunction. This will inform express that work has been done with particular request. As it is asynchronous.
  - Middleware can be used for specific routes `app.use('/route', middlewareFunction)`
  - Middleware can be used to modify requests or perform any operations over them before it reaches to server.

- **What is express router**

  - Express Router is used to create and maintain the routes for our application.
  - It helps us to maintain routes in more modular way

___

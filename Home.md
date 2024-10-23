Welcome to the digital-care wiki!

This project has been set up to use an API that uses an [MVC architecture](https://www.geeksforgeeks.org/mvc-framework-introduction/)

Routes can be found in `/api/apir-routes.php`
Controllers are found in `/app/Controllers`
Models are found in `/app/Models/`

The pattern for accessing data is:
- AJAX request to a api url `/v1/api/clients`
- This url will be set as GET/POST etc in the `api-routes.php`
- This url will corispond with a controller and method on that controller 
`$r->get('/clients', ['ClientController', 'show']);`
- In the controller you will then model data in the database and write you SQL queries in the models. This is to encapsulate the actual logic and reduce the amount of code in the controller. If modelling data is not suitable for what you want to achieve you can create an action instead.
- The result will then be returned as raw JSON to the front end and all DOM manipulation will be done there, this will allow us to potentially reuse the same API endpoint in multiple places in the front end.
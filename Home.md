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
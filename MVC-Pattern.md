## MVC Pattern
The site loosely follows an MVC pattern, utilizing a single file (`index.php`) to route all requests to the appropriate location. The router file calls the necessary `Controller`, which performs all necessary logic, and then passes the resulting `Model` object to the required `View`.

## Definitions
- Router
  - Process request and route to appropriate `Controller`
`Database`
  - Persist records and data
- Controller
  - Process request further and perform necessary logic
  - Create `Model` objects as required
  - Connect `Model` data to required `View`
- Model
  - Define data structures to model site needs
  - Perform `DAL` (Data Access Layer) functions against the `Database`
  - Validate `Model`
- View
  - Display requested `Model` for operations

## Structure
```
- Application/
  - MVC/
    - Controllers/
      - Controller.php
    - Models/
      - Model.php
    - Views/
  - Routes/
    - Route.php
```
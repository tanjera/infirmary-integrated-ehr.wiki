Once project is set up (e.g. .env file is connected with the database, web server is actively serving), using the MVC functionality of Laravel:

1) Build a model with a migration file using `php artisan make:model [name] -m`
2) Configure the model's migration file that was made (specifically the `up` function), located in `/database/migrations/yyyy_mm_dd_ssssss_create_[name]_table.php`
3) Migrate the model into the database using `php artisan migrate`

4) Create the controller using `php artisan make:controller [name]` (e.g. if model is Patient, do PatientController)... controllers will be stored in /app/http/controllers

5) Create the view... can use Bootstrap (https://getbootstrap.com/)

# Project Installation
 
Clone the project
`git clone https://github.com/ezesaf/trip-builder.git`

Install dependencies
`composer install`

Create environment file by renaming .env.example to .env

Change database config according to your local environment

Generate application key
`php artisan key:generate`

Migrate and seed the db
`php artisan migrate —seed`

Serve the application
`php artisan serve`

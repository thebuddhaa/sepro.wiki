Welcome to the sepro wiki!

# Installation

1. Install *Apache Web Server >v2.4.9* with *PHP v5.5.x* support, *MySQL >v5.6.17* independently or install Wamp Server v2.5 or later from the [WampServer](http://www.wampserver.com/en/) site. WampServer includes the required packages.
2. Install Laravel PHP Framework by following the guide at [Laravel Docs](http://laravel.com/docs/5.1/)
> php artisan migrate
3. Go to the web directory where the code is installed on the server in command prompt/terminal. Run the following command to create the remaining parts of the database
4. Run the following command to create the default user
> php artisan db:seed
5. To setup the Room Information, run the *room_info.sql* SQL script in `/public/init.scripts` directory. 
6. Go to the URL which you have setup for the project 
for e.g. 
> http://localhost:8000/
You should get the home page of the application.

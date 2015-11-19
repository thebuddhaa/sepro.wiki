Welcome to the sepro wiki!

# Installation

1. Install *Apache Web Server >v2.4.9* with *PHP v5.5.x* support, *MySQL >v5.6.17* independently or install Wamp Server v2.5 or later from the [WampServer](http://www.wampserver.com/en/) site. WampServer includes the required packages.

Manual Install of LAMP 
  * `sudo apt-get install apache2`
  * `sudo apt-get install php5`
  * `sudo apt-get install mysql-server`
  * `sudo apt-get install php5-mysql`

Install some extensions of json, curl, mcrypt to run and download laravel framework.

2. Install Composer from [Composer site](http://getcomposer.org/) by following this [Tutorial](https://getcomposer.org/doc/00-intro.md)
3. Install Laravel PHP Framework by following the guide at [Laravel Docs](http://laravel.com/docs/5.1/)
  * Some other packages to install using composer(Command: composer: 
    * laravelcollective/html,
    * reportico/laravel-reportico
        
4. Go to the web directory where the code is installed on the server in command prompt/terminal. Run the `php artisan migrate` command to create the database tables
5. Edit `.env` file to set your environment variables and set up Database Credentials.
6. Run the `php artisan db:seed` command to create the default user
7. To setup the Room Information, run the *room_info.sql* SQL script in `/public/init.scripts` directory. 
8. Go to the URL which you have setup for the project 
for e.g. `http://localhost:8000/`
You should get the home page of the application.
![](https://drive.google.com/file/d/0B65c4L73S0ROc1hscE1jSkM0VlU/view?usp=sharing)

# Features

## User
1. **Room Book:** Allow to book the room as per the requirements specified by users. If available the room will be booked. If not, the request will be sent to a queue.
2. **Cancel booking:** Cancel an already booked room by the same user. 
3. **View Rooms:** View already booked rooms. View user's previous room bookings. View the information on the available Rooms.

## Admin
In addition to above operations, admin can perform following actions.

1. **Authorize User:** Authorize Registered User.
2. **Add New Room:** Add a newly constructed room.
3. **View Current Users:** View the current list of users.

## Guest
Guest can only register for access to above features.
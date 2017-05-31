The following installs passhole to a single-user machine.  Though you use a browser to access it, you do not need an Internet connection.  To access it from more than one machine, take a look at *Other Information* below.

1. Look through the code and make sure your passwords aren't getting flung across the Internet to some gangster's house.
2. Install [PHP](http://php.net/downloads.php), remembering to:
  - Copy php.ini-production to php.ini
  - Uncomment ";extension-php_sqlite3.dll", ie. Remove the semi-colon.
3. Copy this repository to your machine somewhere. eg. 'c:\Users\richard\Documents\passhole'
4. Pick a location for your Sqlite3 database file outside the path in #2. eg. 'c:/Users/richard/Documents/passhole.sqlite3'.  Update $db_name in config.php to reflect it.  You don't have to create the file, passhole will do that for you.
5. Change $TEST_STRING to something unique.  eg. 'fadsfadsfdv45097gfhj$#@@'
6. Start the PHP development server. eg. Open a cmd window, type "cd Documents\passhole", then type "c:\php\php.exe -S localhost:8000"
7. Start your favourite browser and browse to http://localhost:8000.
8. When you click on a password field, you are notified that the password has been copied to your clipboard.
9. Paste it wherever you want and you're away to the races!
   
Every time you start your machine you'll have to do #6 again, or you can script it to run on startup.

### Other information
If you want it visible to everyone on your network, you can change the commandline in #6 to "c:\php\php.exe 0.0.0.0:8000."  This is not safe if you don't trust your network, or you are directly connected to the Internet.

Of course, if you already have a PHP-enabled webserver installed, you just have to do options #3-5.  Since you're running a webserver, I don't have to tell you that running this sans SSL is Very Bad as your passwords would be transmitted unencrypted across the Intertubes.
To have the Notifications feature working on your machine:
0) cd to the project directory and run "composer update"

1) Install redis on your machine using this tutorial (stop just before the Securing Redis section): "https://www.digitalocean.com/community/tutorials/how-to-install-and-use-redis"

2) cd to the project directory and then start the redis server using "sudo service redis_6379 start"

3) also from the project directory run: "sudo node socket.js"
If you get any error about missing modules, then install the missing modules using "sudo npm install module_name", till you get no errors when you run "sudo node socket.js"

4) add this line to .env file
"BROADCAST_DRIVER=redis"

5) For now you can fire a notification by going to http://localhost:8000/fire and you'll see the notification appearing in the http://localhost:8000/admin page.
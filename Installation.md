# Installation

You can check software version soon&trade;.

## Steps to run locally:
* Install [git](https://git-scm.com/).
* Run ```git clone https://github.com/PNDaniel/ttClient.git``` on Git Bash on the folder where you want to save the files.
* Run ```git checkout -b development``` if you want to get the code to develop.
* Install [nginx](http://nginx.org/).
* Go to the _nginx_ folder and save a copy of the original ```nginx.conf```.
* Modify ```nginx.conf``` to this:

```
worker_processes  4;
events {
    worker_connections  1024;
}
http {
	upstream backend {
		server <ip>:<port>;
	}
	# To optimize the response of static files
	sendfile	on;
	server {
		# Listen to normal port
		listen		80;
		# Let through files like CSS, JPG, JS, ...
		include mime.types;
		# Alias for this server
		server_name	<name_of_the_server>;
		# Where the HTML files are located
		root <path_to_the_index_folder>;
		# Route for API calls
		location /api/ {
			proxy_pass http://backend;
		}
		# Route for the index
		location ~ ^/*$ {
			index	index.html index.htm;
		}
		# Route for 404 page
		error_page	404	/index.html;
	}
}
```

* Change ```root <path_to_the_index_folder>``` to the folder where you have the ```index.html``` file.
* Change ```server_name <name_of_the_server>``` to the project's domain name.
* Change ```server <ip>:<port>``` to your servers IP and PORT. If you're running the project locally use ```127.0.0.1``` as IP.
* Add to the ```upstream``` area as many servers as you have open. Remember, if you add offline servers to this list, users will experience some failures. More about this in the [Project Architecture](https://cdn.meme.am/instances/59119438.jpg).
* Go to the _nginx_ folder and open a _command line_ in that folder.
* Run ```start nginx```.
* Every time you change ```nginx.conf``` you need to reload, **not restart**, nginx. To do that, run ```nginx -s reload```.
* Going to a browser and accessing to ```localhost``` should retrieve a page saying ```Hello world from <machine>:<port>``` if your NodeJS Server is running.

Head over to the [server repo](https://github.com/PNDaniel/triple_triad) and read the server installation on the Wiki.
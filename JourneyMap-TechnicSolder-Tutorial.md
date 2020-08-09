##### This Tutorial aims for integrating a remote CurseForge mod download with the Technic Solder's mods repository.

To enable this feature few simple steps need to be done but take note that [Technic Solder](http://solder.io/) is intended for experienced system administrators and this short tutorial will not include installing solder, for this go to the [Solder Documentation](http://docs.solder.io/) site.

The JourneyMap authors have uploaded a solder-friendly mod download that complies with the solder mods repository [structure](http://docs.solder.io/v0.7/docs/zip-file-structure), the upload is visible on [JourneyMap's CurseForge page](https://www.curseforge.com/minecraft/mc-mods/journeymap). The direct download link for that mod can now be pulled from CurseForge and it looks like this:

```
https://edge.forgecdn.net/files/2981/596/[solder]journeymap-1.15.2-5.7.0b3.zip
```

To include it in the Technic Solder mod repository a simple URL redirection should be set in it's web server configuration. 

Let's add this file to the mods repository first for it to be visible in the solder interface.
In this case, the file's name is

    journeymap-1.15.2-5.7.0b3.zip

so in our mods repository in the /mods folder we can make a 'journeymap' folder and place the file inside. Next we can log in to the solder web gui and add the mod as usual with the mod slug 'journeymap' and the mod version '1.15.2-5.7.0b3' to generate the proper repository link and to let solder create md5 hash of the file.

Now let's try making the changes with the example mods repository nginx web server [configuration](http://docs.solder.io/v0.7/docs/example-web-server-configs). 
Here it is with our 'example.com' website and our 'repository' subdomain:

```
server {
    listen 80; #IPv4
    listen [::]:80; #IPv6

    # Host that will serve this project.
    server_name     repository.example.com;

    # Useful logs for debug.
    access_log      /var/log/nginx/repository.example.com/access.log;
    error_log       /var/log/nginx/repository.example.com/error.log;
    rewrite_log     on;

    # The location of repo directory.
    root            /var/www/repository.example.com/;
    index index.php index.html index.htm;

    location / {
        # URLs to attempt, including pretty ones.
        try_files $uri $uri/ /index.html;
        autoindex on;
        autoindex_exact_size off;
        autoindex_localtime on;
    }
  
    # We don't need .ht files with nginx.
    location ~ /\.ht {
            deny all;
    }

    # Hide dot files/folders
    location ~ .*/\. {
           return 403;
    }

    # Set header expirations on per-project basis
    location ~* \.(?:ico|css|js|jpe?g|JPG|png|svg|woff)$ {
            expires 365d;

    }
}
```
Take note that the above configuration is utilizing separate subdomains for the mods repository (recommended configuration). If you are using the same domain for the mods repository and for the solder app the paths need to be changed accordingly.

We need the server to answer with a 301 Moved Permanently status code to redirect our file request to CurseForge servers, so we need to add
```  
    location = /mods/journeymap/journeymap-1.15.2-5.7.0b3.zip {
        return 301 https://edge.forgecdn.net/files/2981/596/[solder]journeymap-1.15.2-5.7.0b3.zip;
    }
```
to our nginx config file and place it inside the 'server' section like this:

```
server {
    listen 80; #IPv4
    listen [::]:80; #IPv6

    # Host that will serve this project.
    server_name     repository.example.com;

    # Useful logs for debug.
    access_log      /var/log/nginx/repository.example.com/access.log;
    error_log       /var/log/nginx/repository.example.com/error.log;
    rewrite_log     on;

    # The location of repo directory.
    root            /var/www/repository.example.com/;
    index index.php index.html index.htm;

    location / {
        # URLs to attempt, including pretty ones.
        try_files $uri $uri/ /index.html;
        autoindex on;
        autoindex_exact_size off;
        autoindex_localtime on;
    }
  
    # We don't need .ht files with nginx.
    location ~ /\.ht {
            deny all;
    }

    # Hide dot files/folders
    location ~ .*/\. {
           return 403;
    }

    # Set header expirations on per-project basis
    location ~* \.(?:ico|css|js|jpe?g|JPG|png|svg|woff)$ {
            expires 365d;
    }
    
    location = /mods/journeymap/journeymap-1.15.2-5.7.0b3.zip {
        return 301 https://edge.forgecdn.net/files/2981/596/[solder]journeymap-1.15.2-5.7.0b3.zip;
    }
}
```

Now we need to restart the nginx service to apply the changes.

To verify your settings you can issue:
```
wget -S http://repository.example.com/mods/journeymap/journeymap-1.15.2-5.7.0b3.zip
```
to get a full server response or a simple
```
curl http://repository.example.com/mods/journeymap/journeymap-1.15.2-5.7.0b3.zip
```
to get the 301 status code only.

The server answer when using wget should contain something this:
```
  HTTP/1.1 301 Moved Permanently
  Server: nginx/1.2.1
  Date: Sat, 13 Jun 2015 11:10:50 GMT
  Content-Type: text/html
  Content-Length: 184
  Connection: keep-alive
  Location: https://edge.forgecdn.net/files/2981/596/[solder]journeymap-1.15.2-5.7.0b3.zip
```

**Warning:**

If you are using a direct path in the solder configuration file, example:
```
'repo_location' => '/var/www/repository/',
```
the file should be left in the mods repository for the app to access it (it will not be used as a source for mod downloads).
If your repo_location variable in solder.php is set to a remote repository like this:

```
'repo_location' => 'http://repository.example.com/',
```
the file can be deleted locally because it will be downloaded from CurseForge servers.


bochen415

all credit goes to GenPage and techbrew
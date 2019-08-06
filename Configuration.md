# Configuration de Nginx
```conf
server {
    listen 80;
    server_name brob.local *.brob.local;
    root "C:/laragon/www/brob/public";
	client_max_body_size 100M;
    fastcgi_read_timeout 1800;
    
    index index.html index.htm index.php;
 
    location / {
        try_files $uri $uri/ /index.php?_url=$uri&$args;
		autoindex on;
		
		if ($request_method = 'OPTIONS') {
        add_header 'Access-Control-Allow-Origin' '*';
        add_header 'Access-Control-Allow-Methods' 'GET, POST, PUT, DELETE, OPTIONS';
        add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range';
        add_header 'Access-Control-Max-Age' 1728000;
        add_header 'Content-Type' 'text/plain; charset=utf-8';
        add_header 'Content-Length' 0;
        return 204;
     }
    }
    
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass php_upstream;		
        if ($request_method ~* "(GET|POST|PUT)") {
            add_header "Access-Control-Allow-Origin" *;
        }
    }
	
	
    charset utf-8;
	
    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }
    location ~ /\.ht {
        deny all;
    }
}
```
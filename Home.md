TODO

Installation de GITEA
https://luxagraf.net/src/gitea-nginx-postgresql-ubuntu-1804


Lien à regarder https://api.gouv.fr/api/api-geo.html

Install UWSGI as a service: https://serverfault.com/questions/775965/wiring-uwsgi-to-work-with-django-and-nginx-on-ubuntu-16-04
http://terria.io/Documentation/guide/deploying/setting-up-geoserver/

### TIP - CORS - NGINX
```bash
     if ($request_method = 'OPTIONS') {
        # add_header 'Access-Control-Allow-Origin' '*';
        # OR
        if ( $http_origin ~* (http?://(.+\.)?(ssdom1|ssdom2|...)\.domain.org$) ) {
            add_header "Access-Control-Allow-Origin" "$http_origin";
        }
        if ( $http_origin ~* (http://XX.XX.XXX.?(2|3|4)) ) {
            add_header "Access-Control-Allow-Origin" "$http_origin";
        }

        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
        #
        # Custom headers and headers various browsers *should* be OK with but aren't
        #
        add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range';
        #
        # Tell client that this pre-flight info is valid for 20 days
        #
        add_header 'Access-Control-Max-Age' 1728000;
        add_header 'Content-Type' 'text/plain; charset=utf-8';
        add_header 'Content-Length' 0;
        return 204;
     }
     if ($request_method = 'POST') {
        add_header 'Access-Control-Allow-Origin' '*';
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
        add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range';
        add_header 'Access-Control-Expose-Headers' 'Content-Length,Content-Range';
     }
     if ($request_method = 'GET') {
        add_header 'Access-Control-Allow-Origin' '*';
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
        add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range';
        add_header 'Access-Control-Expose-Headers' 'Content-Length,Content-Range';
     }
```
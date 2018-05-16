
Editing Home
#up to cup num
user  root;
worker_processes  4;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;


events {
    #one worker max connections
    worker_connections  5000;
    #I/O Multiplexing
    use epoll;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;
    server_tokens off;
    client_body_buffer_size 1024k;
    client_header_buffer_size 1024k;
    client_max_body_size 1m;
    large_client_header_buffers 4 1024k;

    client_body_timeout 10;
    client_header_timeout 10;
    send_timeout 10;

#    limit_zone slimits $binary_remote_addr 25m;
#    limit_conn slimits 196;

    proxy_connect_timeout 5;
    proxy_read_timeout 60;
    proxy_send_timeout 5;
    proxy_buffer_size 16k;
    proxy_buffers 4 64k;
    proxy_busy_buffers_size 128k;
    proxy_temp_file_write_size 128k;
    proxy_temp_path /usr/local/nginx/cache_temp/temp_dir;
    proxy_cache_path /usr/local/nginx/cache_temp/cache levels=1:2 keys_zone=cache_one:200m inactive=1d max_size=30g;

    upstream  cloudpager_web {
        ip_hash;
        server   10.21.230.154:443;
        #server   10.21.231.57:443;
    }

    upstream  cloudpager_api {
        ip_hash;
        server   10.21.231.199:8443;
        #server 10.21.231.177:8443;
    }

    server {
        listen        80;
        server_name   alpha.nc.inhuawei.com;

        location / {
            proxy_pass https://alpha.nc.inhuawei.com;
        }
    }

    server {
        listen       443; #ssl http2 default_server;
        server_name  alpha.nc.inhuawei.com;
#        ssl_certificate /etc/nginx/ssl/nginx.crt;
#        ssl_certificate_key /etc/nginx/ssl/nginx.key;


        ssl on;
        ssl_certificate /usr/local/nginx/conf/vhosts/zshu.crt;
        ssl_certificate_key /usr/local/nginx/conf/vhosts/zshu.key;
        ssl_session_timeout 10m;
        ssl_session_cache    shared:SSL:10m;
        ssl_protocols  SSLv2 SSLv3 TLSv1;
        ssl_ciphers  HIGH:!aNULL:!MD5;
        ssl_prefer_server_ciphers   on;



        gzip  on;
        gzip_comp_level    5;
        gzip_min_length    2048;
        gzip_proxied       any;
        gzip_vary          on;

        gzip_types
           application/atom+xml
           application/javascript
           application/json
           application/ld+json
           application/manifest+json
           application/rss+xml
           application/vnd.geo+json
           application/vnd.ms-fontobject
           application/x-font-ttf
           application/x-web-app-manifest+json
           application/xhtml+xml
           application/xml
           font/opentype
           image/bmp
           image/svg+xml
           image/x-icon
           text/cache-manifest
           text/css
           text/plain
           text/vcard
           text/vnd.rim.location.xloc
           text/vtt
           text/x-component
           text/x-cross-domain-policy;
        #location ~* \.(gif|jpg|png|htm|html|css|js|flv|ico|swf)$ {
        #        proxy_pass http://127.0.0.1:80;
        #        proxy_redirect off;
        #        proxy_set_header Host $host;
        #        proxy_cache cache_one;
        #        proxy_cache_valid 200 302 1h;
        #        proxy_cache_valid 301 1d;
        #        proxy_cache_valid any 1m;
        #        expires 30d;
        #}
        location / {
           proxy_pass   https://cloudpager_web;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
        }

        location /cloudpager {
           proxy_pass   https://cloudpager_api;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
        }

        location /openplatform/router {
           proxy_pass   https://alpha.nc.inhuawei.com/cloudpager/v1/postRouter;
           proxy_set_header Host $host;
           proxy_set_header X-Real-IP $remote_addr;
           proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
           proxy_set_header X-Forwarded-Proto $scheme;
        }
#        location = /50x.html {
#           root   /usr/share/nginx/html;
#        }
    }
}
                        


                                                                                                                                                             
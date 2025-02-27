# Example nginx config
## With files deployed for access via `aes.example.com` inside `/var/www/aes.example.com`

<br>

```
server {

  server_name aes.example.com;

  root /var/www/aes.example.com;

    location / {
      index index.html;
      try_files $uri $uri/ /index.html =404;
      autoindex off;
    }

}
```
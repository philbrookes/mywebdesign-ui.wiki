```
server {
  listen 0.0.0.0:80;
  server_name api.mywebdesign.dev;
  location ~ /.* {
    proxy_pass http://46.101.61.38:8300/$uri;
  }
}
```
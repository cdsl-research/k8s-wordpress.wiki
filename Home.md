Nginx設定

```
location / {
    sub_filter_once off;
    sub_filter '192.168.210.220:30081' 'wp-stg';
    proxy_pass http://192.168.210.220:30081;
    proxy_set_header Accept-Encoding "";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```
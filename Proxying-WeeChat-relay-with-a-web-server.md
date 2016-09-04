[TODO: motivation]

## nginx

An example configuration could look like this, with your usual web server configuration where the ellipsis (`[...]`) is:
```nginx
upstream weechat {
    server 127.0.0.1:8000;
}

server {
        [...]
        location /weechat {
                proxy_pass https://weechat;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "Upgrade";
                proxy_read_timeout 604800;
                proxy_set_header X-Real-IP $remote_addr;
        }
}
```

## Apache

Make sure the modules _proxy_ and _proxy_wstunnel_ are loaded. Then add the following to your SSL enabled server configuration:

```apache
ProxyPass "/weechat" "ws://localhost:8000/weechat"
ProxyPassReverse "/weechat" "ws://localhost:8000/weechat"
```
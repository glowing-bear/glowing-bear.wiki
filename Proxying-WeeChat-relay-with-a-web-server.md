[TODO: motivation]

## nginx

An example configuration could look like this, with your usual web server configuration where the ellipsis (`[...]`) is:
```nginx
server {
        [...]
        location /weechat {
                proxy_pass http://localhost:8000/weechat;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "Upgrade";
                proxy_read_timeout 604800;
                proxy_set_header X-Real-IP $remote_addr;
        }
}
```

## Apache

Make sure the modules ```proxy``` and ```proxy_wstunnel``` are loaded. Then add the following to your SSL enabled server configuration:

```apache
ProxyPass "/weechat" "ws://localhost:8000/weechat"
ProxyPassReverse "/weechat" "ws://localhost:8000/weechat"
```
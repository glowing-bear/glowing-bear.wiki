Whether there's a nasty firewall in your way or you don't want to have to rotate certificates in more than one place, there are many good reasons to proxy your relay behind your web server. It's easy to do this because the relay only listens to the `/weechat` endpoint, so everything else goes to your web server as normal. This way, you can use it on port 443 without issues. Neat, huh?

## Things to remember

Ensure that the relay is accessible only via TLS (SSL). You don't want to accidentally connect to it over unencrypted http. (Access to the WeeChat relay means you can do `/exec`, so anyone with the relay password can gain access to your server!). **Make sure you always use encryption to connect to your relay!**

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
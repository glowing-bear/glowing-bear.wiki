Whether there's a nasty firewall in your way or you don't want to have to rotate certificates in more than one place, there are many good reasons to proxy your relay behind your web server. It's easy to do this because the relay only listens to the `/weechat` endpoint, so everything else goes to your web server as normal. This way, you can use it on port 443 without issues. Neat, huh?

## Things to remember

Ensure that the relay is accessible only via TLS (SSL). You don't want to accidentally connect to it over unencrypted http. (Access to the WeeChat relay means you can do `/exec`, so anyone with the relay password can gain access to your server!). **Make sure you always use encryption to connect to your relay!**

## nginx

An example configuration could look like this, with your usual web server configuration where the ellipsis (`[...]`) is:
```nginx
limit_req_zone $binary_remote_addr zone=weechat:10m rate=5r/m;  # Set up brute force protection
server {
        [...] # Your config goes here!
        location /weechat {
                proxy_pass http://localhost:8000/weechat; # Change the port to the one your relay uses
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;   # These two lines ensure that the connection
                proxy_set_header Connection "Upgrade";    # is upgraded to a WebSocket
                proxy_read_timeout 604800;                # This prevents timeouts (unwanted disconnects)
                proxy_set_header X-Real-IP $remote_addr;  # Let WeeChat see the client's IP
                limit_req zone=weechat burst=1 nodelay;   # Brute force prevention
        }
}
```

## Apache

Make sure the modules ```proxy``` and ```proxy_wstunnel``` are loaded. Then add the following to your SSL enabled server configuration:

```apache
ProxyPass "/weechat" "ws://localhost:8000/weechat"
ProxyPassReverse "/weechat" "ws://localhost:8000/weechat"
```
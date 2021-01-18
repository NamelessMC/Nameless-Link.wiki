List of breaking changes or database migrations in each update
## 1.0 series
### 1.0 to 1.1
New `WEBSERVER_BIND` variable that defaults to `127.0.0.1`. If you need it to bind to all interfaces (can be insecure!), set it to `0.0.0.0` (previous default). 
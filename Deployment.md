## Staging/Testing deployment

We are using a setup with an Apache vhost configuration to proxy the node app.

The `public` folder of the app has to contain the following in the `.htaccess` file:
```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /myreactapp/
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-l
RewriteRule . /myreactapp/index.html [L]
</IfModule>
```


After building the app via `npm run build` we utilize pm2 to serve the app on port 500

`pm2 serve build/ 5000 --name "my-test-app" --spa`

## Production

The production build is served directly from the Apache document root folder.
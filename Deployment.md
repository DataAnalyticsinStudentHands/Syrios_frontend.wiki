## Staging/Testing deployment

We are using a setup with an Apache vhost configuration to proxy the node app. The vhost configuration for instance uses
```
<Location /test>
       ProxyPass         http://localhost:5000
       ProxyPassReverse  http://localhost:5000
</Location>
```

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
Furthermore, the React Router must use the `basename` setting e.g.
```
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';
import { BrowserRouter as Router } from 'react-router-dom';

ReactDOM.render(
  <React.StrictMode>
    <Router basename={'/test'}>
      <App />
    </Router>
  </React.StrictMode>,
  document.getElementById('root')
);
```
And last but not least, the `packge.json` file for the app has to use the `homepage` setting, e.g.
```
"homepage": "/test",
```

After building the app via `npm run build` we utilize pm2 to serve the app on port 500

`pm2 serve build/ 5000 --name "my-test-app" --spa`

The app settings don't impact local development and we can still utilize `npm run start` without any issues.

## Production

The production build is served directly from the Apache document root folder.
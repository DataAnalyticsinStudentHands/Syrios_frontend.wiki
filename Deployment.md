## Staging/Testing deployment

We are using a setup with an Apache vhost configuration to proxy the node app.

After building the app via `npm run build` we utilize pm2 to serve the app on port 500

`pm2 serve build/ 5000 --name "my-test-app" --spa`
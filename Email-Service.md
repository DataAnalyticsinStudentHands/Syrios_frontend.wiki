# Set up Nodemailer on Strapi_V4

# Create the Service

- before create the service run

```
npm i --save nodemailer
```

## Set up the service

Go to Path: ./src/api/download/services/download.js

```jsx
const { createCoreService } = require('@strapi/strapi').factories;
const nodemailer = require('nodemailer'); 

const transporter = nodemailer.createTransport({    
    sendmail: true,    
    newline: "unix",    
    path: "/usr/sbin/sendmail",  
});

module.exports = createCoreService('api::download.download',({strapi})=>({
    send(from, to, subject, text) {
        // Setup e-mail data.
        const options = {
            from,
            to,
            subject,
            text,
        };

        // Return a promise of the function that sends the email.
        return transporter.sendMail(options);
    },
}));
```

## Use the service in Controller

Go to Path: ./src/api/download/controllers/download.js

```jsx
const { createCoreController } = require('@strapi/strapi').factories;

module.exports = createCoreController('api::download.download', ({ strapi }) => ({

  async send(ctx) {    
    const from =ctx.request.body.from    
    const fullName =ctx.request.body.fullName    
    
    strapi.service('api::download.download').send(
      from,       
      'shaotianhao1997@gmail.com', // to   
      'Strapi Download Data',     // Email Subject 
      `${fullName} request download data, and the email is ${from}`  // Email content
    );
 
    // Send response to the server.    
    ctx.send({      
      ok: true,    
    });  
  },

}));
```

## Create custom routes

Go to Path: ./src/api/download/routes/

create new file name: custom-download.js

```jsx
module.exports = {
    routes: [
        { 
            "method": "POST", 
            "path": "/download", 
            "handler": "download.send", 
            "config": { 
                "policies": [] 
            }
        }
    ],
  };
```

# After deploying on the server

Go to Strapi website

Setting ⇒ Users & Permission Plugin ⇒ Roles ⇒Permissions ⇒ Download ⇒ Select send

And Save!

# Testing

```json
https://syrios.cs.uh.edu/api/download

{
    "from":"tshao@cougarnet.uh.edu",
    "fullName":"Tianhao Shao"
}
```

## Result

```json
{
    "ok": true
}
```
# Reference

https://docs.strapi.io/developer-docs/latest/development/backend-customization/services.html#adding-a-new-service
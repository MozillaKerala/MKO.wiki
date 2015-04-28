# Configuring Sails

**Note : Following procedure is only recommended for production.**

Here we will host this as a sub-domain.

`$ cd /srv/www/<domain_name>/subdomains/`

`$ git clone git@github.com:MozillaKerala/MKO.git`

This will create a sails folder called 'MKO'

`$ cd MKO`

 Install dependencies listed in package.json

`$ npm install`

Start the server in production environment using pm2 module with --prod option

`$ pm2 start app.js --prod`


Thi
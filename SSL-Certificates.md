## Install Let's Encrypt
```sh
brew install letsencrypt
```

## Set Deployment Settings
Turn off `https only` flag in the deployment settings.

## Get the Express server ready

Add this middleware to your Express app. Be sure to add it BEFORE any middleware that redirects http to https, because this endpoint must be http.

```js
// Read the Certbot response from an environment variable; we'll set this later:

const letsEncryptReponse = process.env.CERTBOT_RESPONSE;

// Return the Let's Encrypt certbot response:
app.get('/.well-known/acme-challenge/:content', function(req, res) {
  res.send(letsEncryptReponse);
});
```

## Create the certificate files using certbot

1. Start certbot: `sudo certbot certonly --manual`
1. Enter the site url when prompted (die-lernwerkstatt.org)
1. certbot will display a Challenge Response string in the format: `xxxxxxxxxxxxxxxxxxx.yyyyyyyyyyyyyyyyyy`
1. LEAVE CERTBOT WAITING IN THIS STATE. Do not press enter yet or exit.
1. Go to the deployment dashboard and view app settings: under Settings/Configuration see 'Application Settings'
1. Create/Edit the CERTBOT_RESPONSE var's value to match the Challenge Response from step a.
1. Wait for the app to restart.
1. Test the setting by visiting http://die-lernwerkstatt.org/.well-known/acme-challenge/whatever NOTE THE HTTP, NOT HTTPS
1. It should display the Challenge Response string. If this happens, go on to the next step. If not, do whatever it takes to get that URL to return the CR string before proceeding, or you will need to repeat this entire process.
1. Return to Certbot and press Enter to continue.
1. If all goes as planned, certbot will tell you everything worked and display the location of the created certs. You'll use this location in the next step. Note that you might not be able to inspect the contents of the folder due to OS permissions. If in doubt, sudo ls /etc/letsencrypt/live/www.example.com to see if the files exist.

## Convert
Convert `.pem` to `.pfx` with openssl:

```shell
sudo openssl pkcs12 -inkey /etc/letsencrypt/live/www.die-lernwerkstatt.org/privkey.pem -in /etc/letsencrypt/live/www.die-lernwerkstatt.org/fullchain.pem -export -out ~/Documents/www-cert.pfx
sudo openssl pkcs12 -inkey /etc/letsencrypt/live/die-lernwerkstatt.org/privkey.pem -in /etc/letsencrypt/live/die-lernwerkstatt.org/fullchain.pem -export -out ~/Documents/cert.pfx
```


## Upload

1. Upload the certificates under `TLS/SSL Settings/Private Key Certificates/Upload`
1. Adjust Bindings to point to the new certificates
1. Note that this whole process should be done twice: for a version with `www` and without

## Reset Deployment Settings
Turn on back `https only` flag in the deployment settings.

Links:

1. [SO answer on SSL](https://stackoverflow.com/a/40199581)
1. [SO answer on pem to pfx](https://stackoverflow.com/a/808742)
1. [Medium Article on SSL](https://medium.com/should-designers-code/how-to-set-up-ssl-with-lets-encrypt-on-heroku-for-free-266c185630db#.ldr9wrg2j)
1. [Medium Article on SSL](https://medium.com/@franxyzxyz/setting-up-free-https-with-heroku-ssl-and-lets-encrypt-80cf6eac108e#.67pjxutaw)
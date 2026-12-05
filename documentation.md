## Initialize an npm project
If you do not have the server installed.

    npm init -y
    npm install --save-dev http-server

## Start the local web server
For ordinary local testing over HTTP:

    npx http-server . -a 127.0.0.1 -p 8080 -c-1

## Run with the supplied HTTPS certificates

Assuming:

    localhost.pem contains the certificate
    localhost-key.pem contains the private key

    npx http-server . -a 127.0.0.1 -p 8443 -S -C localhost.pem -K localhost-key.pem -c-1

 ## Published Site

 This appliction is pushed to github and immediately picked up by the netlify web site. You can connect and log into this site with:
 
     https://app.netlify.com/projects/rcsongs/overview

The url to access this web site is:

    https://rcsongs.netlify.app/


# Introduction
This guide will go through steps required to set up this project in `production` environment and run it on your server.

In this guide I'll be using `Windows Server 2019` with `nginx` and `Github Desktop`, you can replace OS with Linux distributions and/or use other web servers.
# Prerequisites
This guide assumes you already have necessary knowledge in using this software:
* Windows Server 2019
* [MongoDB](https://www.mongodb.com/try/download/community)
* [NodeJS](https://nodejs.org/en/download/)
* [Nginx](https://nginx.org/en/docs/windows.html)
* [Github Desktop](https://desktop.github.com/)
* [MongoDB Compass](https://www.mongodb.com/try/download/compass)

# Installation
## Clone Repo and install dependencies
Use Github Desktop to clone this repo. Open PowerShell in the cloned directory and install dependencies by running this command:

`npm install`
## Install pm2
To install `pm2` run this command:

`npm install -g pm2`
## Setting up Config
In project folder you will find a file called `config-example.js`, create a copy and call if `config.js`. Open `config.js` and replace the following properties:
* `helmet.directives`: change `example.com` with your domain name
* `public.staticLinkProd`: replace it with the link to your static server (you can set it up in Nginx config file)
* `mongodb.uriProd`: replace it with the link to your MongoDB instance
* `session.secret`: replace it with a long random string
* `domainName`: replace it with your domain name

You can leave other settings untouched.
## Creating a User

### New Way
Create single-use registration key by running the following command:

`node ./misc/createRegistrationKey.js`

Give registration key/link to user, then find newly created user on admin panel and add the following permissions: `admin` (for administrator users. gives access to everything) or `filestorage` (gives access to Filestorage only).

### Old Way
Create a user by running the following command:

`node ./misc/createUser.js`

It will ask for environment (choose **prod**), username (used to login, **USERNAMES MUST NOT REPEAT**), password (used to login) and a nickname (displayed name). After running the script open `MongoDB Compass` and connect to your instance. Open `users` collection, find newly created user and add the following permissions: `admin` (for administrator users. gives access to everything) or `filestorage` (give access to Filestorage only).
## Build Bundles and Start the Processes
Build bundles by running the following command:

`npm run build:prod`

This will compile scripts and styles for each page. Now, start multiple processes of the application by running this command:

`pm2 start ./pm2.config.js`

Now, `pm2` will manage the application processes, but to enable autostart of the application on server restart you will have to google how to make `pm2` autostart on Windows machines as it's not the topic of this guide.

Congratulations, you are now running the application in production mode. If you already set up `Nginx` as a reverse proxy, your app should be available on the internet. You can use other tools not listed in Prerequisites to renew SSL Certificates or run `pm2` with autostart.
# Updating the Application
Whenever a new update is out, all you need to do is:
1. Open Github Desktop and fetch origin, then pull origin
2. Run `npm run build:prod` to build new bundles
3. Run `pm2 reload all` to restart each process, without stopping the application

***

Now that's it, feel free to use your Filestorage and share it with anyone.
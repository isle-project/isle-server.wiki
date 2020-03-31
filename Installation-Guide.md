# Setting up the Server

This tutorial will walk you through the steps to set up an instance of the ISLE server program to serve your students. 

## Prerequisites

Running the server requires the following software tools:

* [git][git]: version control
* [Node.js][node-js]: JavaScript runtime (version `>= 10.0`)ee: 
* [MongoDB][mongodb]: NoSQL document database

The ISLE server should run on a POSIX-based system (preferably a Linux distribution). For this guide, we assume that you are on the latest Ubuntu LTS release. The steps will be similar for other distributions (e.g., Debian or CentOS), but might need to be slightly adapted.

### Installing Node.js

We will use `nvm` (“Node.js Version Manager”) to install Node.js, the JavaScript runtime used by the ISLE server. `nvm` allows you to install the newest versions of Node.js (which are not currently available through `apt`) and manage multiple installations at once. Following the official `nvm` [documentation][nvm-docs], we can use `curl` or `wget` to download and run a script to install `nvm` in your home directory (specifically to `~/.nvm`):

```bash
$ curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.2/install.sh | bash
```

```bash
$ wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.2/install.sh | bash
```

To use `nvm` right away, you need to either log out and in again or source the `~/.profile` file again:

```bash
$ source ~/.profile
```

To ensure that `nvm` is up and running, we can print its version

```
nvm --version
```

We can now install the latest LTS release of Node.js via

```bash
$ nvm install --lts
```

(Tip: running `nvm ls-remote` will print a list of all available versions)

This will also install `npm`, the official package manager used by Node.js to install external dependencies.

### Installing MongoDB

Let's first run the following command to update the packages list to ensure that you have the most recent version of the listings:

```bash
$ sudo apt update
```

To install MongoDB, we can use `apt` since Ubuntu's package repositories include an up-to-date version of MongoDB:

```bash
$ sudo apt install -y mongodb
```

After installation, the database server should automatically be started. To check, run

```bash
$ sudo systemctl status mongodb
```


### Installing git

You can install Git by running

```bash
$ sudo apt-get install git-core
```

Afterwards, you can clone the git repository to acquire the source code:

```bash
$ git clone https://github.com/isle-project/isle-server
```

After changing into the new directory

```bash
$ cd isle-server
```

we can install its external dependencies via

```bash
$ npm install
```

## Configuration

You will now need to make a few changes to the contents of the `isle-server` directory. For example, you might have noticed that the files in the `credentials` folder have been encrypted (or rather [transcrypted][transcrypt]) to protect sensitive information. Please get in touch in case you would like to get access to our configuration.

Otherwise, you want to override the JSON files in this folder. 

By default, we use [Mailgun][mailgun] to send email notifications. The **mailgun.json** file should look as follows:

```json
{
	"user": "<user>",
	"pass": "<pass>"
}
```

where `<user>` and `<pass>` are your [Mailgun][mailgun] credentials.

The **tokens.json** file is a JSON file with two keys:

```json
{
	"writeAccess": "<instructor_key>",
	"jwtKey": "<passphrase>"
}
```

The `<instructor_key>` should be replaced with a chosen key that can be handed to faculty to obtain instructor access to the server on the [isle-dashboard][isle-dashboard]. The `<passphrase>` can be any confidential string. It is used to sign the JSON web tokens used for user authentication.

Finally, you want to change the `etc/config.json` file. It looks like this:

```
{
	"namespacesDirectory": "./../public",
	"server": "https://isle.heinz.cmu.edu",
	"certificate": "/srv/ssl/isle_heinz_cmu_edu_cert.cer",
	"key": "/srv/ssl/isle.heinz.cmu.edu.key",
	"mongodb": "mongodb://localhost/isle-db"
}
```

You should change the `server` field to the server address from where your requests will be processed. Since ISLE requires HTTPS, you will need a SSL certificate and key. The paths for the certificate and key should be entered into the `certificate` and `key` fields, respectively. You will need to receive these files from a certificate authority. [Let's Encrypt][lets-encrypt] is a popular certificate authority which generates certificates for free. You can leave the `mongodb` field as-is unless you desire to host your MongoDB instance on a separate database server than your ISLE application server.

## Setting up nginx

We suggest to use [nginx][nginx] as the web server for the ISLE server program. You can obtain a recent version of the software via `apt`:

```bash
$ sudo apt install nginx
```

The `isle-server` repository contains server configuration files for use with [nginx][nginx] in the [/etc/nginx](https://github.com/isle-project/isle-server/tree/master/etc/nginx) sub-directory. To use the contents of this configuration directory in place of the existing [nginx][nginx] confinpm install -g npmguration directory, you can copy the contents of the configuration directory to `/etc`.

```bash
$ sudo cp -R /path/to/isle-server/etc/nginx /etc/nginx
```

Warning: you might want to backup an existing `/etc/nginx` directory first via `sudo mv /etc/nginx /etc/nginx-backup`.

After editing the ISLE server configuration located in `sites-available` to point to the correct certificate locations and changing the server name, create a symlink to enable it:

```bash
$ sudo ln -s /etc/nginx/sites-available/isle /etc/nginx/sites-enabled/isle
```

Finally, restart [nginx][nginx].

```bash
$ sudo service nginx restart
```

## Start the ISLE server program

Navigate again into the isle-server directory. To start the server program in the background, we advise to use a program like [pm2][pm2] to ensure that the process runs continuously. As `sudo`, install it with the command

```bash
npm install pm2 -g
```

With `pm2`, we can start the server as follows:  

```bash
pm2 start lib/index.js --name isle-server
```

The ISLE server should now be up and running and accept requests!

## Setting up Jitsi (optional)

To enable the video conference capabilities in ISLE, which are powered by [Jitsi][jitsi], you need to connect to a specified Jitsi server. 

-   To setup a new Jitsi server, follow the instructions in their [Quick Install guide](https://github.com/jitsi/jitsi-meet/blob/master/doc/quick-install.md). As of March 2020, installing Jitsi on Ubuntu 16.04 should work out of the box when following these instructions; other distributions or newer Ubuntu versions yield installation issues that have to be manually resolved.

-   Install `prosody`:

```bash
wget https://packages.prosody.im/debian/pool/main/p/prosody-trunk/prosody-trunk_1nightly747-1~xenial_amd64.deb
```
```bash
dpkg -i prosody-trunk_1nightly747-1~xenial_amd64.deb
```

-   Install `jitsi-meet-tokens` via command

```bash
apt-get install jitsi-meet-tokens
```

-   Change the Prosody configuration to use [JSON web tokens][jwt] for authentication. 
-   Make sure that the Prosody `app_id` and `app_secret` match corresponding `appId` and `appSecret` fields in the `credentials/jitsi.json` file of the cloned isle-server repository. 
-   Finally, the `server` field in `credentials/jitsi.json` should be set to the [FQDN](https://github.com/jitsi/jitsi-meet/blob/master/doc/quick-install.md#set-up-the-fully-qualified-domain-name-fqdn-optional) of the Jitsi Meet instance.

- To change the default appearance of Jitsi meet, the `interface_config.js` file in `/usr/share/jitsi-meet` should be updated. Refer to the version of the file inside the `etc/jitsi-meet` folder of this repository for the Jitsi interface configuration used in ISLE.

## Jibri for Jitsi Recordings + Live Streaming (optional)

The following video tutorial describes the steps involved in setting up one or more [Jibri][jibri] instances on other servers for recording Jitsi Meet sessions in ISLE:

https://jitsi.org/news/learn-how-to-live-stream-and-record-on-your-jitsi-meet-install/

Newer versions of Chrome require an additional step. From the Jibri README.md file:

> Add chrome managed policies file and set CommandLineFlagSecurityWarningsEnabled to false. It will hide warnings in Chrome. You can set it like so:


```bash
mkdir -p /etc/opt/chrome/policies/managed
echo '{ "CommandLineFlagSecurityWarningsEnabled": false }' >>/etc/opt/chrome/policies/managed/managed_policies.json
```

Troubleshooting: In case of Java errors encountered the logs in `/var/log/jitsi/jibri`, it is advised to [install Java 8][install-java8]. 

To set it as the default:

```bash
sudo update-java-alternatives --list
sudo update-java-alternatives --set java-1.8.0-openjdk-amd64
```

Afterwards, you will want to install the [isle-dashboard][isle-dashboard] on your remote server and locally install the [isle-editor][isle-editor] to author lessons.

[git]: http://git-scm.com/
[node-js]: https://nodejs.org/en/
[mongodb]: https://mongodb.com
[nvm-docs]: https://github.com/nvm-sh/nvm#installing-and-updating
[mailgun]: https://www.mailgun.com/
[isle-dashboard]: https://github.com/isle-project/isle-dashboard
[lets-encrypt]: https://letsencrypt.org/
[nginx]: https://www.nginx.com/
[install-java8]: https://tecadmin.net/install-oracle-java-8-ubuntu-via-ppa/
[isle-dashboard]: https://github.com/isle-project/isle-dashboard
[isle-editor]: https://github.com/isle-project/isle-editor
[jibri]: https://github.com/jitsi/jibri
[jitsi]: https://jitsi.org/
[pm2]: https://github.com/Unitech/pm2
[jwt]: https://github.com/jitsi/lib-jitsi-meet/blob/master/doc/tokens.md

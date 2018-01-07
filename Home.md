Hi Jim,

here's what i have. there is a LOT of info here.

CODE REPO

I've moved the theme code to this repo, which is public:

https://github.com/ccbayer/phx-horizon-theme

I think it'd be best to transfer this to a phoenix or zimmer design github account instead of being on mine.

The repo only includes the theme code. it does not include databases, content / media, or plugins. 

There are two branches:

DEV - all new code and changes should be cut from, and merged into this branch.
MASTER - when ready to deploy to the server, merge dev > master and deploy master to the server (more on that below, or they can read the readme on the github repo).

there's no staging branch because there's no staging server or environment.

ENVIRONMENT

Admin Panel:
Server - https://platform.cloudways.com/server
Applications - https://platform.cloudways.com/apps
User: tactics@zimmer-design.com
PW

Site IP: 159.89.134.248
Site Temp URL: http://woocommerce-137787-398980.cloudwaysapps.com/

SFTP / SSH CREDS:
Address: 159.89.134.248
User: master_zkbpjtktxs
PW: jcb7dQHU

Local Environment
Since it's only been me so far, i just set up a local server. Originally I had set this site up on a local Trellis-Bedrock-Sage stack but moved away from that since it would not work with the host we wanted to use (trellis requires root access to the server). 

An easy way to set up a local server is by using https://local.getflywheel.com <= works for mac / windows, is a self-contained virtual machine and takes like 5 mins to set up. easier than MAMP. Recommended.

Once you set up your wordpress environment locally, you should see a generic wordpress theme page. Next, you'll want to pull down all of the content, media, and plugins from prod into your local environment.

To compile the front-end, make sure you have node, npm, bower, and gulp installed globally.

Start with the plugins because we will be using one of them to sync environments:

* FTP into the prod server using the SFTP creds above
* Navigate to the following path: applications/aqqtkahyua/public_html/wp-content/plugins/
* Copy everything inside to your local plugins directory.
* Log In to wordpress locally, and activate all plugins
* you'll need a license key for WP Migrate DB Pro, which is the plugin i use to sync the databases. Note that this is my personal key, so please don't share: 
302f3051-3e94-4e64-b95f-b998aff5dffe

Ideally the client will buy a license of their own (Jim?)

* you may also need a license for Advanced Custom Fields Pro depending on the work you're doing, you can also use my key for now: 
b3JkZXJfaWQ9Njk4OTd8dHlwZT1kZXZlbG9wZXJ8ZGF0ZT0yMDE1LTExLTMwIDAzOjMzOjQz

Once your plugins are active, open a new browser tab and visit:

http://woocommerce-137787-398980.cloudwaysapps.com/wp-admin/tools.php?page=wp-migrate-db-pro#settings

copy the connection info "secret key" to your clipboard:

Inline image 1

Then, on your local box, go to the Migrate DB Pro page under tools:

Inline image 2

Click 'settings' and make sure the key is entered, as well as the permissions set to push:

Inline image 5

To pull down the content, click the migrate tab and select:

* PULL (Replace this site's db with remote db)
Here you will enter the "secret key" from the prod server. it should automatically connect.
Inline image 6

under the TABLES section, select all except for user and user_meta:

Inline image 7

Leave "Exclude Post Types" unchecked and "Advanced Options" as default.
For Media, select "Compare then Download"

Finally, you should save hte migration profile so that you can fetch remote data later. All in all, your config should look like the attached file (pull-from-prod.png).

Note that it is possible to enter content locally and push it up to the remote server with this plugin. i don't recommend that unless you are sure you have the latest locally, since you can clobber content by doing that.

Now, your local site should be entirely synced - content and all - with the remote site.

Compiling The Front End

The theme is based on Sage, which uses modern To compile front end, make sure you have node, npm, bower, and gulp installed globally. 
After those are installed, install the dependencies by navigating to the theme directory:

`cd ./wp-content/themes/phoenix`

then run:

`npm install && bower install`

once that's done, you can compile the code by running:

`gulp`

if you're making ongoing changes, run `gulp watch` and it will recompile changes you've made in the asset folder to the dist folder automatically. 

DEPLOYMENT AND WORKFLOW

I've created a git deploy method that will run the front-end build stuff (npm, bower, gulp compile CSS / JS / fonts / etc) on the server, so that we do not have to commit these files to the repo. This also means we can deploy files using git instead of sftp. ideally this would be done with circle ci or travis so it would happen automatically but i didn't have time to configure that.

To deploy, add a new remote to your local git repo for the prod server:

git remote add production master_zkbpjtktxs@159.89.134.248:./git/phx-horizon-theme.git
Pull down the latest from master, after you've merged your changes from dev into it of course:

`git pull origin master`

Once you've got it all, push it *up* with:

`git push production master`

This will prompt you to log in with the `master_zkbpjtktxs` user.

A git hook will run the front-end build and copy the built theme to the correct live directory.

note that the root dir is: `/home/master/applications/aqqtkahyua/public_html/`






WORDPRESS CREDS 
URL http://woocommerce-137787-398980.cloudwaysapps.com/wp-admin
User wchiou@phoenixclosures.com
PW pay86FMhEA







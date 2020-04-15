# Resources
* [cPanel Documentation](https://documentation.cpanel.net/)
* [cPanel Git Version Control](https://documentation.cpanel.net/display/72Docs/Git+Version+Control)
* [cPanel Directory Privacy](https://documentation.cpanel.net/display/84Docs/Directory+Privacy#)
* [cPanel Guide to Git](https://documentation.cpanel.net/display/CKB/Guide+to+Git)

# SSH access
* From local machine
  * Attempt to ssh into server
```
ssh -p 2222 user_namer@server_ip_address
[enter my.bluehost.com account password]
```
* If not authorized, contact Bluehost tech support to enable access - via chat
* Check that ssh works

## Enable password-less SSH access
* From local machine
  * Generate SSH keys
    * See [How To Set Up SSH Keys on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-centos7)
* Login to my.bluehost.com
* Navigate to Advanced -> SSH
  * Click "Manage SSH Keys"
  * Click "Import Key"
  * Paste in public key
  * Click "Import"
* Password-less SSH access should now be enabled.

# Workflow
## Site Creation
* Create bitbucket remote repo
* On server
  * Create vanilla site (enable coming soon)
  * Disable core , plugin, theme auto update
  * Create local git repo on server
    * Only themes and plugins should be in GIT - no core code
  * Export database and add to git
  * Push to remote repo
* On local machine
  * Pull code from remote repo
  * Create site
  * Import database
  * Configure site, add themes, plugins, custom code etc.
## Initial Deploy


* Use All-in-One WP Migration plugin to export db, files, content, media
to copy prod to local

## Updating site content

## Adding released theme and plugins

## Copy prod site to local

## Backups

* Options use git or use staging site ?
* Only use Git for custom themes and plugins ?
* Let bluehost auto update core and released themes/plugins

# Site Migration
## Local server to Local server
### Method 1
* This method does not use Git
* Uses Local by Flywheel site export/import functionality
* **On local server 1**
  * Export site using Local by Flywheel GUI
    * This will create {site_name}.zip export file
      * Export file contains, source files, media files and database 
  * Upload file to Google Drive
* **On local server 2**
  * Download export file from Google Drive
  * Import file using Local by Flywheel GUI

### Method 2
* This method uses Git

## Local server to Production server
### Initial Deploy
#### Method 1
* Use All-in-One WP Migration plugin to export db, files, content, media
* Don't like this method as it overwrites default site built by _**Bluehost**_

#### Method #2
* Generate database dump
* Create tarball for media files
* Use SSH and git to transfer source files
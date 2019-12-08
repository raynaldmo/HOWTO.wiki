# Resources
* [cPanel Documentation](https://documentation.cpanel.net/)
* [Directory Privacy](https://documentation.cpanel.net/display/84Docs/Directory+Privacy#)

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
* Use All-in-One WP Migration plugin to export db, files, content, media
* Dont like this method as it overwrites default site built by Bluehost

* Second option
* Generate database dump
* Create tarball for media files
* Use SSH and git to transfer source files
*
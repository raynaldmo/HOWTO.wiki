# Resources
* [cPanel Documentation](https://documentation.cpanel.net/)
* [Directory Privacy](https://documentation.cpanel.net/display/84Docs/Directory+Privacy#)

# SSH access
*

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
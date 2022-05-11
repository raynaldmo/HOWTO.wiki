
## Docker
* [Docker Desktop for Mac](https://hub.docker.com/editions/community/docker-ce-desktop-mac)
* [Restart Docker from command line](https://forums.docker.com/t/restart-docker-from-command-line/9420/6)
  * ```$ killall Docker && open /Applications/Docker.app```

## DDEV-Local
* [DDEV-Local](https://ddev.readthedocs.io/en/latest/)
* [DDEV Drupal Multisite](https://github.com/drud/ddev-contrib/tree/master/recipes/drupal8-multisite)
* [Sharing your DDEV-Local site via a public URL using "ddev share" and ngrok](https://www.drupaleasy.com/blogs/ultimike/2019/06/sharing-your-ddev-local-site-public-url-using-ddev-share-and-ngrok)

### Installation
* Homebrew - macOS/Linux
* For macOS (both amd64 and arm64) and Linux users, we recommend installing and upgrading via Homebrew (macOS)  
 or Homebrew on Linux (Linux)
```
brew install drud/ddev/ddev
```
* If you would like more frequent "edge" releases then use brew install drud/ddev-edge/ddev instead.
* As a one-time initialization, ```run mkcert -install```
* Later, to upgrade to a newer version of DDEV-Local, run:
```
ddev poweroff && brew upgrade drud/ddev/ddev
```

### Debugging
* [PHP Step Debugging](https://ddev.readthedocs.io/en/stable/users/step-debugging/)
* VSCode launch.json
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Listen for Xdebug",
            "type": "php",
            "request": "launch",
            "port": 9003,
            "pathMappings": {
		"/var/www/html": "${workspaceRoot}"
	    }
        },
        {
            "name": "Launch currently open script",
            "type": "php",
            "request": "launch",
            "program": "${file}",
            "cwd": "${fileDirname}",
            "port": 0,
            "runtimeArgs": [
                "-dxdebug.start_with_request=yes"
            ],
            "env": {
                "XDEBUG_MODE": "debug,develop",
                "XDEBUG_CONFIG": "client_port=${port}"
            }
        },
        {
            "name": "Launch Built-in web server",
            "type": "php",
            "request": "launch",
            "runtimeArgs": [
                "-dxdebug.mode=debug",
                "-dxdebug.start_with_request=yes",
                "-S",
                "localhost:0"
            ],
            "program": "",
            "cwd": "${workspaceRoot}",
            "port": 9003,
            "serverReadyAction": {
                "pattern": "Development Server \\(http://localhost:([0-9]+)\\) started",
                "uriFormat": "http://localhost:%s",
                "action": "openExternally"
            }
        }
    ]
}
```
* ```.ddev/docker-compose.xdebug.yaml```
* _Not sure if this file is needed_
```
version: "3.6"
services:
    web:
        extra_hosts:
            - "host.docker.internal:192.168.65.2"
```
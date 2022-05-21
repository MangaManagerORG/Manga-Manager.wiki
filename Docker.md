## Docker

This suite of applications can be run using Docker!
In the repo's root you can find a docker-compose.yml to use or derive
your docker run command from. Truly essential is to expose
port `3000` and map the volumes for `/manga` and `/covers`. If you want persistent
environment settings for the Desktop Environment also map `/config`.

The stable releases are built from the master branch of this repo,
nightlies are built from the develop branch.

## docker-compose.yml
**Important**: This is just a template. Modify the values accordingly.
The lines prefixed by `#` are comments and not executed.
```

# This Docker is based on Linuxserver.io's Webtop Base Image.
# For information about more available options to use, please
# refer to this page: https://docs.linuxserver.io/images/docker-webtop
#
# SECURITY ADVISORY: Do not expose this passwordless sudo container
# to the public. If you want to use this remotely use a VPN.
# Should you need to login at any point, the default user's credentials are:
# USER: abc   PASS: abc

version: "3.4"

services:
  manga-manager:
    image: thepromidius/manga-manager:nightly
    ports:
      # Web UI
      - "3000:3000"
      # OPTIONAL: RDP Port for browser-less connection
      # - "3389:3389"
    volumes:
      - /your/manga/directory:/manga
      - /your/covers_images/directory:/covers
    environment:
      - PUID=1000
      - PGID=1000
      # Background Stuff:
      - TITLE="Manga Manager"
      # OPTIONAL:
      - UMASK=022
      - TZ=Europe/Berlin
      - KEYBOARD=en-us-qwerty
      # Specify a subfolder to use with reverse proxies, i.e.: /subfolder/
      - SUBFOLDER=/
    # You need this setting if your Docker version is below 20.10.10
    # See: https://docs.linuxserver.io/faq#jammy
    # security_opt:
    #   - seccomp=unconfined
```

![Screenshot-1](/project-docs/screenshot-1.png)

![Screenshot-2](/project-docs/screenshot-2.png)



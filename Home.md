Welcome to the PixNyanNyan-api wiki!

## Environment variables

```
RECAPTCHA_SITE_KEY={PUBLIC SITE KEY}
RECAPTCHA_SECRET_KEY={SECRET RECAPTCHA KEY}
SECRET_KEY_BASE={SECRET RAILS KEY}
JWT_SECRET={JWT KEY}
MAX_IMAGE_KB_SIZE=5120
MAX_POST_MESSAGE_WORDCOUNT=300
ALLOWED_ORIGIN=http://localhost:4200|http://example.com|http://example2.com

#BYPASS_RECAPTCHA=1
```

## API

The following shows detail API usage and descriptions, however, they're subject to change in the future.

### Cable(Websocket)

* Broadcasting changes made to posts

### [Config](https://github.com/PixNyanNyan/PixNyanNyan-api/wiki/Config-Endpoint)

* Retrieve backend configurations.

### [Thread](https://github.com/PixNyanNyan/PixNyanNyan-api/wiki/Thread-Endpoint)

* Display posts in nested structure

### [Post](https://github.com/PixNyanNyan/PixNyanNyan-api/wiki/Post-Endpoint)

* Submit post
* Delete posts
* Search posts

### [Admin login](https://github.com/PixNyanNyan/PixNyanNyan-api/wiki/Admin-Login-Endpoint)

* Login using credentials
* Renew JWT auth token

### Admin management

* CRUD admins (require superadmin privilege)

### Complaint

* User filing complaint against unwanted/inappropriate contents.
* Admins reviewing complaints

### Blocklist

* TBA
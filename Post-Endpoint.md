### POST /api/posts (create)

param|type|optional
-----|----|--------
title|string|yes
author|string|yes
email|string|yes
message|string|conditional*
image|file|conditional*
parent_post_id|integer|yes
delete_password|string|yes
client_id|string|yes
g-recaptcha-response|string|no

*At least one of `message` or `image` should exists.

### DELETE /api/posts

param|type|optional
-----|----|--------
id|array of integers|no
passwd|string|conditional*
del_pic|boolean|yes

*Admin can delete without passwd.

### GET /api/posts/search

param|type|optional
-----|----|--------
by_identity_hash|string|yes*
by_tripcode|string|yes*
by_client_id|string|yes*
by_content|string|yes*
lower_limit|integer|yes
upper_limit|integer|yes
client_id|string|yes

*Without `by_` params, nothing will be returned.
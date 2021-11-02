# API Routes

## `/servers`
A logged in user may view, create, edit, and delete a server

* `GET /servers/:id`
* `POST /servers/:id`
* `PATCH /servers/:id`
* `DELETE /servers/:id`

(Probably need a route to get all servers, so users can search servers to join)
* `GET /servers`

## `/channels`
A logged in user may view, create, edit, and delete a channel
* `GET /channels/:id`
* `POST /channels/:id`
* `PATCH /channels/:id`
* `DELETE /channels/:id`

## `/server_members`
A logged in user may join a server (POST) or leave a server (DELETE)

* `POST /server_members`
* `DELETE /server_members`
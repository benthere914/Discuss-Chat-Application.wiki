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
* `GET /servers/:serverId/:channelId`
* `POST /servers/:serverId/:channelId`
* `PATCH /servers/:serverId/:channelId`
* `DELETE /servers/:serverId/:channelId`

## `/server_members`
A logged in user may join a server (POST) or leave a server (DELETE)
* `GET /server_members`
* `POST /server_members`
* `DELETE /server_members`

## `/channel_messages`
A logged in user may view, create, edit, and delete messages

* `POST /channel_messages`
* `GET /channel_messages`
* `DELETE /channel_messages`
* `PATCH /channel_messages`

## `/private_messages`
A logged in user may view, create, edit, and delete messages

* `POST /private_messages`
* `GET /private_messages`
* `DELETE /private_messages`
* `PATCH /private_messages`
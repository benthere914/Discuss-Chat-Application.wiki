# API Routes

## `/servers`
A logged in user may view, create, edit, and delete a server

* `GET /users/:userId/servers/`
* `POST /users/:userId/servers/`
* `PATCH /servers/:serverId`
* `DELETE /servers/:serverId`

(Probably need a route to get all servers, so users can search servers to join)
* `GET /servers`

## `/channels`
A logged in user may view, create, edit, and delete a channel
* `GET /servers/:serverId/channels`
* `POST /servers/:serverId/channels`
* `PATCH /channels/:channelId`
* `DELETE /channels/:channelId`

## `/server_members`
A logged in user may join a server (POST) or leave a server (DELETE)
* `GET /server/:serverId/members`
* `POST /server/:serverId/members`
* `DELETE /members/:memberId`

## `/channel_messages`
A logged in user may view, create, edit, and delete messages

* `POST /channels/:channelId`
* `GET /channels/:channelId/messages`
* `DELETE /messages/:messageId`
* `PATCH /messages/:messageId`

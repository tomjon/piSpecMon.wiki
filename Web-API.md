The Web API, which is provided by the [[Flask Server]] and used by the UI, consists of the following calls:

## GET /caps

Get an object containing allowed models and modes.

## GET|PUT /defaults

Get or set rig configuration defaults.

## GET|PUT /rig

Get or set rig configuration.

## HEAD|GET|PUT|DELETE /monitor

This endpoint is used to get monitor status, or start or stop the monitor.

## GET /config

Get an array of sweep configurations currently stored.

## DELETE /config/<config_id>

Delete a sweep configuration and all the associated spectrum data.

## GET /range/<config_id>

Get the number of spectrum sweeps and the latest sweep timestamp for a sweep configuration.

## GET /data/<config_id>

Get the spectrum data associated with a sweep configuration.

## GET /users

Get an array of all users.

## GET|PUT|DELETE /user/<name>

Get, set or delete user details.

## GET|POST /user

This endpoint allows the currently logged in user to get or set their details, or change their password.

## POST /login

Send login credentials and start a user session.

## GET /logout

Logout by deleting the current user session.

## GET|POST /export/<config_id>

Export (POST) or download (GET) all spectrum data associated with a sweep configuration.

## GET /stats

Get statistics about the storage of spectrum data.
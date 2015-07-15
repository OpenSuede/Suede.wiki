The following is a proposed outline of the features that are scheduled for inclusion in upcoming versions of suede.

## Proposed Milestones

### version 0.1-alpha
**Client** (javascript)
* Make Websocket connection to server
* send heartbeat to server

**Server** (c++)
* Accept incoming WebSocket Connections from client
* Monitor heartbeats of clients
* Maintain list of IP's of active connections.
* Must be able to track and maintain list for 10,000+ connections on a single server
* if client list is too large, system must gracefully alert but stop accepting new requests

### version 0.2-alpha
**Client** (javascript)
* Take inventory of client memory and report to server
* Be able to be deployed with additional developer procedures
* Accept RPC's for procedures included in deployment and return PID
* Report procedure status report upon completion or upon server request

**Server** (c++)
* Take in client memory reports and maintain available resource list
* Ability to send RPC's to client and track active PID's
* Receive request RPC return value.

The project is composed from multiple components.

 - `common/models/` contains definition of models that are shared by both the server
  and the client.

 - `client/loopback/` provides an isomorphic loopback client with offline synchronization.
  The client needs some client-only models for data synchronization. These
  models are defined in `client/loopback/models/`.

 - `rest/` contains the REST API server; it exposes the shared models via
  REST API.

 - `client/` is the Polymer app project.

 - `server/` is the API server that brings the Loopback server components.
OAuth is a form of third-party authorization.  It uses client ID's, client secretes, and tokens, all of which are sent to specified routes between an API server and an authorization server.  This is used to ensure a user or system is who they claim to be.

When a client requests information from an OAuth enabled API server, the API server will send a request with the client's information to an authorization server, along with a predefined endpoint for the authorization server to respond to.  The authorization server will respond back with a client ID and secret.  The API server can use this to then make another request for a client token.  When a token is received, it can be added to the client's data on the API server, and can be re-used for immediate access for a set amount of time.

1. Client makes request to an API server.
2. The API server sends a client ID, the requested scope, and a redirect URI to an authorization server.
3. The authorization server responds on the given URI with a client ID and client secret.
4. The ID and secret are sent to another endpoint on the authorization server, along with a new redirect URI for them to use.
5. The authorization server responds again with an encrypted token that is valid for a set amount of time.
6. The client can now access the API server's resource that was requested, as long as their client ID remains the same and their associated token is still valid.
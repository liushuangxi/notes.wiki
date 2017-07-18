## Permission Resources
* Users: root
* Roles: ROOT/GUEST
* Permissions: read/write
## Key-Value Resources
        * exact keys
            * A permission on /foo is for that exact key or directory, not its children or recursively
        * prefixes
            * /foo* is a prefix that matches /foo recursively, and all keys thereunder, and keys with that prefix
            * .* alone is permission on the full keyspace
    * Settings Resources
    * API endpoints
        * Get auth status
            * GET /v2/auth/enable
        * Enable auth
            * PUT /v2/auth/enable
        * Disable auth
            * DELETE /v2/auth/enable
        * Get a List of Users
            * GET/HEAD /v2/auth/users
        * Get User Details
            * GET/HEAD /v2/auth/users/$username
        * Create Or Update A User
            * PUT /v2/auth/users/$username
        * Remove A User
            * DELETE /v2/auth/users/$username
        * Get Role Details
            * GET/HEAD /v2/auth/roles/$role
        * Get a list of Roles
            * GET/HEAD /v2/auth/roles
        * Create Or Update A Role
            * PUT /v2/auth/roles/$role
        * Remove A Role
            * DELETE /v2/auth/roles/$role
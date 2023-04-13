### .NET
* Shared/Models/Policies defines policies for client and server.
* Policies are enforced with [Authorize] tags on controller endpoints. 
* Claims generated through RolesClaimsPricipalFactory are used for client-side policies by mapping Okta Groups to role claims.
* Claims returned from Okta default authorization server are used for server-side policies.

### Okta
* Security > API > Claims
> These are the claims used by the API for authorization.

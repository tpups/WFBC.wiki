### .NET
* Client app constructs two HttpClient instances in Program.cs:
   * PublicClient for requests that do not require authentication/authorization.
   * WfbcServerAPI for authenticated requests. This client supplies access tokens when making requests to the API. 
* Shared/Models/Policies defines policies for client and server.
* Policies are enforced on server side with [Authorize] tags on controller endpoints. 
* Claims generated through RolesClaimsPricipalFactory are used for client-side policies by mapping Okta groups to role claims.
* Claims returned from Okta default authorization server are used for server-side policies.

### Okta
* Okta group membership defines what endpoints a user is authorized to access
* Security > API > Claims
   * These are the claims used by the API for authorization.

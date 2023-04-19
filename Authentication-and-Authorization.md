Project implements PKCE-enhanced Authorization Code flow.

# .NET
* Client app constructs two HttpClient instances in Program.cs:
   * PublicClient for requests that do not require authentication/authorization.
   * AuthenticatedClient for authenticated requests. This client supplies access tokens when making requests to the API.
* Shared/Models/Policies.cs defines policies for client and server.
* Authentication is implemented on server side with [Authorize] tags on controller endpoints.
   * `[Authorize]` will allow any authenticated user.
   * `[Authorize(Policy = Policies.IsCommish)]` will only allow members of Okta Commish group.
   * `[Authorize(Policy = Policies.IsManager)]` will only allow members of Okta Managers group.
* Okta groups are mapped to separate claims through GroupsClaimsPricipalFactory then used for client-side policies.
   * `groups: ["Everyone","Managers","Commish"]` becomes `Managers: Managers` and `Commish: Commish`.
* Claims returned from Okta default authorization server are used for server-side policies.
   * Configured to return `Managers: Managers` and `Commish: Commish` based on Okta group membership.

# Okta
* Okta group membership defines what endpoints a user is authorized to access
* Security > API > Claims
   * These are the claims used by the API for authorization.

# Certificates
### Generate certificate for Okta
* Can use certbot on Digital Ocean server via ssh.
* Generate for "login.wfbc.page wfbc.page"
   * `sudo certbot certonly --manual --preferred-challenges dns`
* CERT: `sudo nano /etc/letsencrypt/live/login.wfbc.page/fullchain.pem` (top part)
* KEY: `sudo nano /etc/letsencrypt/live/login.wfbc.page/privkey.pem`
* CHAIN: `sudo nano /etc/letsencrypt/live/login.wfbc.page/chain.pem`

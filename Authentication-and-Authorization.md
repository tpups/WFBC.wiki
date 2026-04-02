# Zitadel
* Project implements PKCE-enhanced authorization code flow with Zitadel as SSO identity provider.
* Zitadel roles define which endpoints a user is authorized to access.
* Claims returned from Zitadel default authorization server are used for server-side policies.
   * Configured to return `Managers: Managers` and `Commish: Commish` based on Zitadel role membership.
   * These are the claims used by the API for authorization.

# .NET
* Client app constructs two HttpClient instances in Program.cs:
   * PublicClient for requests that do not require authentication/authorization.
   * AuthenticatedClient for authenticated requests. This client supplies access tokens when making requests to the API.
* Shared/Models/Policies.cs defines policies for client and server.
* Zitadel roles are mapped to separate claims through GroupsClaimsPricipalFactory then used for client-side policies and authorization.
   * `groups: ["Everyone","Managers","Commish"]` becomes `Managers: Managers` and `Commish: Commish`.
* Authentication is implemented on server side with [Authorize] tags on controller endpoints.
   * `[Authorize]` will allow any authenticated user.
   * `[Authorize(Policy = Policies.IsCommish)]` will only allow members of Zitadel Commish role.
   * `[Authorize(Policy = Policies.IsManager)]` will only allow members of Zitadel Managers role.


# Certificates
### Generate certificate for Okta
* Can use certbot on Digital Ocean server via ssh.
* Generate for "login.wfbc.page wfbc.page"
   * `sudo certbot certonly --manual --preferred-challenges dns`
* CERT: `sudo nano /etc/letsencrypt/live/login.wfbc.page/fullchain.pem` (top part)
* KEY: `sudo nano /etc/letsencrypt/live/login.wfbc.page/privkey.pem`
* CHAIN: `sudo nano /etc/letsencrypt/live/login.wfbc.page/chain.pem`

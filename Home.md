Welcome to the WFBC wiki!

This project began development in October 2020 on .NET Core 3.2, was upgraded to .NET 5.0 in February 2021, and most recently to .NET 7.0 in April 2023. It is comprised of a Blazor Web Assembly client app and a REST API to assist in the management of a fantasy baseball league.

The client app is styled using Sass as a preprocessor for the layout and Tailwind as a postprocessor for pages and components.

Authentication is handled by Okta via PKCE for the client app and JWT for the API. Authorization implements .NET Policies based on Okta group membership.

The API serves data from a Mongo database hosted on MondoDB Atlas.

The project is containerized in Docker. It is hosted by Digital Ocean on an ubuntu droplet.
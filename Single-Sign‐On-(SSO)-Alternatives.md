This guide outlines how to integrate the identity providers given below into Wapy.dev.

## Keycloak Integration

This section assumes you have a Keycloak server running and accessible (e.g., at `http://localhost:8080`) with a realm and client already created.

👉 For installation instructions, refer to the [official Keycloak documentation](https://www.keycloak.org/getting-started/getting-started-docker).

🔧 **Keycloak Client Configuration**

- Access settings
  - **Client type**: Select `OpenID Connect`
  - **Root URL**: Set this to the same value as `SITE_URL` in your `.env` file.
  - **Valid Redirect URIs**: `/api/auth/oauth2/callback/keycloak`
- Capability config settings
  - Client authentication: Set to `ON`
- Change the rest of the settings as per your requirements.
- Save the client configuration.

🔑 **Credentials**
- Go to the **Credentials** tab.
- Ensure `Client Authenticator` is set to `Client ID and Secret`.
- Copy the `Client Secret` value.

📄 **Environment Variables**

Add the following to your `.env` file:

```plaintext
GENERIC_AUTH_PROVIDER=keycloak
GENERIC_AUTH_CLIENT_ID=<Your Keycloak Client ID>
GENERIC_AUTH_CLIENT_SECRET=<Your Keycloak Client Secret>
GENERIC_AUTH_ISSUER=http://localhost:8080/realms/<Your Realm Name>
```

> **Note**: The issuer URL must include the realm, e.g.: `http://keycloak-domain.com/realms/your-realm-name`.

## Authentik Integration

This section assumes you have an Authentik server running and accessible (e.g., at `http://localhost:9000`) and an OAuth2 application already created.

👉 For installation and setup, see the [Authentik documentation](https://docs.goauthentik.io/docs/install-config/).

🔧 **Application & Provider Configuration**

- Provider: `OAuth2/OpenID Provider`
  - Set the `Redirect URI` to `{SITE_URL}/api/auth/oauth2/callback/authentik` and replace `{SITE_URL}` with your actual `SITE_URL`. (Ex: `http://localhost:3000/api/auth/oauth2/callback/authentik`)
  - Save the application.

- Go to **Providers**, select your OAuth2 provider:
  - Copy the `Client ID` and `Client Secret`.
  - Note the **Issuer URL**, which should look like: `https://my-authentik-domain.com/application/o/slug/`. Replace `<slug>` with your application slug.

> ✅ Tip: Test the Issuer URL in your browser to ensure it resolves correctly.

📄 **Environment Variables**

Add the following to your `.env` file:

```plaintext
GENERIC_AUTH_PROVIDER=authentik
GENERIC_AUTH_CLIENT_ID=<Keycloak Client ID>
GENERIC_AUTH_CLIENT_SECRET=<Keycloak Client Secret>
GENERIC_AUTH_ISSUER=<AUTHENTIK_URL>/realms/<Keycloak Realm Name>
```

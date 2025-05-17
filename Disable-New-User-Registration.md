To disable new user registrations in your application, follow these steps:

- **Update `.env` File**

Open your .env file and set the following environment variable:

```env
DISABLE_USER_REGISTRATION=true
```

> ⚠️ Important: Ensure your own user account is already created before enabling this setting. Once enabled, no new users will be able to register.

- **Apply Changes**

Restart your Docker containers to apply the new environment variable:

```bash
docker compose -p wapydev down
docker compose -p wapydev up -d
```
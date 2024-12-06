## Configuration Guide

### APP_SECRET_KEY
- A random key used for JWT token generation.
- Example:  
  ```bash
  openssl rand -base64 32
  ```

### DISCORD_CLIENT_ID & DISCORD_CLIENT_SECRET
- Create an application at [Discord Developer Portal](https://discord.com/developers/applications).
- You can get both the `Client ID` and `Client Secret` from Oauth2 page.

  ![Discord OAuth Setup](https://github.com/cool9850311/StreamPlatformLite/blob/main/images/discord_oauth.png)

### DISCORD_ADMIN_ID & DISCORD_GUILD_ID
- Enable Discord developer mode:  
  Settings → Advanced → Developer Mode.
- To get `Admin ID`:  
  Right-click the admin user and select "Copy User ID."
- To get `Guild ID`:  
  Right-click the guild (server) and select "Copy Guild ID."

  ![Discord Developer Mode](https://github.com/cool9850311/StreamPlatformLite/blob/main/images/discord_debeloper_mode.png)

### DOMAIN & FRONTEND_DOMAIN
- Replace `example.com` with your actual domain.  
- Example:  
  `example.com/api` → `google.com/api`

### NUXT_PUBLIC_BACKEND_URL & NUXT_PUBLIC_BACKEND_URL
- Replace `https://example.com/api` with your actual BACKEND_URL.  
- Example:  
  `https://example.com/api` → `https://google.com/api`
- Add the redirect URL in your Discord Application → OAuth2 → Redirects.  
  Example:  
  `https://example.com/api/oauth/discord`
  
- Use the [OAuth2 URL Generator](https://discord.com/developers/docs/topics/oauth2#oauth2) to generate the authorization URL.  
  Required scopes: `identify`, `guilds.members.read`.

- Example of `NUXT_PUBLIC_DISCORD_URL`:  
  ```
  https://discord.com/oauth2/authorize?client_id=YOUR_CLIENT_ID&response_type=code&redirect_uri=https%3A%2F%2Fexample.com%2Fapi%2Foauth%2Fdiscord&scope=guilds.members.read+identify
  ```

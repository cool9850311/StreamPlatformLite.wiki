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

  ![Discord OAuth Setup](https://github.com/cool9850311/StreamPlatformLite/blob/main/docs/config/discord_oauth.png)

### DISCORD_ADMIN_ID & DISCORD_GUILD_ID
- Enable Discord developer mode:  
  Settings → Advanced → Developer Mode.
- To get `Admin ID`:  
  Right-click the admin user and select "Copy User ID."
- To get `Guild ID`:  
  Right-click the guild (server) and select "Copy Guild ID."

  ![Discord Developer Mode](https://github.com/cool9850311/StreamPlatformLite/blob/main/docs/config/discord_developer_mode.png)

### DOMAIN & FRONTEND_DOMAIN
- Replace `example.com` with your actual domain.  
- Example:  
  `example.com/api` → `google.com/api`

### NUXT_PUBLIC_BACKEND_URL
- Replace `https://example.com/api` with your actual BACKEND_URL.  
- Example:  
  `https://example.com/api` → `https://google.com/api`
- Add the redirect URL in your Discord Application → OAuth2 → Redirects.  
  Example:  
  `https://example.com/api/oauth/discord`
  

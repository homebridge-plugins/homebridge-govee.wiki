## Plugin Setup

* You need to enter your Govee username and password into the configuration
* Instead of the password, you can set **Govee Password File** to the full path of a file that holds only your password (v11.42.0 or later)

## Two-Factor Authentication (2FA)

Govee may require two-factor authentication when logging in. When this happens, the plugin will be unable to connect to the Govee HTTP/AWS services until a verification code is provided.

### How to know if 2FA is required

You will see the following warning in your Homebridge logs:

```
[Govee] [HTTP] disabling client as 2FA verification required - a code has been sent to your email, please add it to the "code" field in your plugin config and restart Homebridge.
```

### Steps to resolve

1. **Check your email** - When the plugin detects that 2FA is required, it automatically requests a verification code to be sent to the email address associated with your Govee account.

2. **Add the code to your plugin config** - Open your Homebridge config and add the `code` field to the plugin configuration:

   ```json
   {
     "platform": "Govee",
     "username": "your-email@example.com",
     "password": "your-password",
     "code": "1234"
   }
   ```

   If using the Homebridge UI, you can enter the code in the **Govee 2FA Code** field in the plugin settings, just under the username and password settings.

3. **Restart Homebridge** - The plugin will include the verification code in the login request. If the code is valid, authentication will succeed and the session token will be cached for future use.

4. **Remove the code** - Once the login works, remove the `code` field from your config and save. The plugin keeps using the cached token. If you leave an old code there and Govee asks for 2FA again, the plugin tries the old code and does not ask for a new one.

### Troubleshooting

- **Code expired** - Verification codes are time-limited and last up to 15 minutes. If you see the error `2FA verification code was provided but login still failed`, the code may have expired. Remove the `code` from your config, restart Homebridge to trigger a new code to be sent, then repeat the steps above.
- **Code not received** - Check your spam/junk folder. The email will come from Govee.
- **Repeated 2FA prompts** - If you are repeatedly asked for 2FA after successful logins, ensure your cached token is not being cleared between restarts. Verify your Homebridge storage directory is persistent.

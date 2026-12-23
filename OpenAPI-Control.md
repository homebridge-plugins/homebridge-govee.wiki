OpenAPI control lets the plugin find, read and control your Govee devices through Govee's official cloud API (the "OpenAPI"), using an API key.

## Getting an API key

- In the Govee Home app, open **Settings** and choose **Apply for API Key**, then submit your information
- Govee sends the API key to the email address of your Govee account
- See [Govee's guide to applying for an API key](https://developer.govee.com/reference/apply-you-govee-api-key) for more information

The API key is separate from your Govee username and password. The username and password are used for the AWS and BLE connections - see [[AWS Control|AWS-Control]] and [[Bluetooth Control|Bluetooth-Control]]. You can use the API key on its own, or together with your username and password.

## What OpenAPI is used for

- Finding your devices, reading their state and controlling them
- Devices that only the API key can see are still added to Homebridge, even without a Govee username and password
- When a device has an active AWS connection, the plugin uses AWS first - see [[Connection Methods]] for the order the plugin tries
- Some features need the API key, for example:
  - snapshots and DIY scenes in the scene selector dropdown - see [Scene, Music, DIY Modes](https://github.com/homebridge-plugins/homebridge-govee/wiki/Scene%2C-Music%2C-DIY-Modes#scene-selector)
  - the H5901 water timer, which can only be controlled through the OpenAPI

## Configuration

| Setting | Explanation |
| --- | --- |
| `apiKey` | **Govee OpenAPI Key** - your API key. Optional. |
| `openApiDisable` | **Disable OpenAPI** - turn off OpenAPI discovery and control completely |
| `openApiRefreshTime` | **OpenAPI Refresh Interval** - how often (seconds) OpenAPI devices refresh their status. Must be 30 or more (default 30). Only applies to devices without an active AWS connection. |

## Troubleshooting

When the plugin starts, look for this line in the log:

```
[Govee] [OPENAPI] client enabled and found X device(s).
```

If you see `[OPENAPI] disabling client as ...` instead, the rest of the line gives the reason. For example, `api key not provided` means the `apiKey` setting is empty.

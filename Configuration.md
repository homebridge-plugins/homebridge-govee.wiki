### Required Configuration
Add the following to your Homebridge configuration file in the appropriate place. These following are the basic required fields.
```json
{
   "platform": "Govee",
   "name": "Govee",
   "apiKey": "your-govee-api-key"
}
```
> Please note the `"platform" : "Govee",` line **must not** be changed.

### Additional Configuration
All of these settings are optional - just pick and choose the ones you require.

The following entries are also available to configure through the `homebridge-config-ui-x` plugin settings interface.
<table>
<thead>
<th>Entry</th>
<th>Type</th>
<th>Default</th>
<th>Explanation</th>
</thead>
<tr>
<td><code>debug</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If set to <code>true</code> then more information will be added to the Homebridge log.</td>
</tr>
<tr>
<td><code>debugReqRes</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If set to <code>true</code> then HTTP messages will be added to the log. Not recommended for long-term use.</td>
</tr>
<td><code>disablePlugin</code></td>
<td align="center"><code>bool</code></td>
<td align="center"><code>false</code></td>
<td>If set to <code>true</code> the plugin will remove all Govee accessories from Homebridge and not load the plugin on Homebridge restart.</td>
</tr>
<tr>
<td><code>refreshTime</code></td>
<td align="center"><code>integer</code></td>
<td align="center"><code>30</code></td>
<td>An interval (in seconds) in which your devices will refresh with Govee.</td>
</tr>
</table>
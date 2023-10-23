Below are instructions for performing various testing and debugging actions to help developers debug issues.

# Install integration development version

1. In Home Assistant, go to HACS and click on the Alarm.com integration. This will open up the description page for the Alarm.com integration.
2. Click on the three dots on the top right, then click on "Redownload".

	> <img src="https://user-images.githubusercontent.com/466460/211080884-ec27567f-ebe3-4c02-8437-5d0c924fef86.png" width="50%"/>

3. From the "Select version" menu, select "master", then click download.

	> <img src="https://user-images.githubusercontent.com/466460/211081027-58f35061-2052-4825-a978-05857bcce06a.png" width="50%"/>

4. Restart Home Assistant.

# Get debug data for a single entity

1. In Home Assistant, go to [Settings > Devices & Services > Devices](https://my.home-assistant.io/redirect/devices/). You'll see a list of all of your devices.
2. Click on the device for which you want to get debug information. That will take you to the device's information page.
3. Click on "PRESS" for the device's Debug entity:

	> <img width="50%" src="https://user-images.githubusercontent.com/466460/211083727-074c8ac8-da87-4456-8648-6a1657e58407.png"/>

4. Go to [Settings > System > Logs](https://my.home-assistant.io/redirect/logs/) and click on the debug log for your device:

	> <img src="https://user-images.githubusercontent.com/466460/211083902-03e53e4d-ca9a-4281-8db9-7993e133e0d7.png"/>

5. Use the copy button in the log entry's modal to copy and paste the required information into your GitHub comment. Please don't post a screenshot!

	> <img width="50%" src="https://user-images.githubusercontent.com/466460/211084349-97d0793a-49fe-4f45-b44a-40c700bff5dc.png"/>

# Enable code debugging

1. Adding the following to Home Assistant's `configuration.yaml` file:
```yaml
logger:
  default: warn
  logs:
    custom_components.alarmdotcom: debug
    pyalarmdotcomajax: debug
```
2. Restart Home Assistant
3. Perform the Alarm.com action that needs debugging.
4. Review the logs by going to <a href="https://my.home-assistant.io/redirect/logs/" target="_blank">Settings > System > Logs</a>.
5. Once on the logging page, click on the "Load Full Logs" button at the bottom of the page.
6. Use `Ctrl+F` to use your browser's search function to find the relevant entries.
7. When done, turn off debugging mode by removing the lines you added to `configuration.yaml` and restarting Home Assistant.

# Install the ADC command line tool

**WARNING:** _The `adc` command line tool dumps information about your Alarm.com devices. This may leak sensitive information such as your location, your name, or names of your family members (i.e.: if your devices have names like "Noah's Bedroom Right Window"). When posting, be sure you manually remove any information that you don't want to share publicly._

1. Install [Python >= 3.11](https://www.python.org/downloads/).
2. Install [pyalarmdotcomajax](https://github.com/pyalarmdotcom/pyalarmdotcomajax) via pip: `pip install pyalarmdotcomajax`.
* If you're being asked to install a specific published version (e.g.: `v0.5.0-beta`), use the format `pip install pyalarmdotcomajax==0.5.0-beta`.
* If you're being asked to install a version from a git repo, use the format `pip install git+https://github.com/pyalarmdotcom/pyalarmdotcomajax.git@branch-name-here`.
3. You can now use ADC in the command line. Below are useful commands:

|Command Template Name|Command|Description|
|----|----|----|
|Basic|`adc -u "YOUR_USERNAME" -p "YOUR_PASSWORD" get`|Shows human-readable device statuses.|
|Raw JSON|`adc -v -u "YOUR_USERNAME" -p "YOUR_PASSWORD" get`|Same as above, but returns the server's raw responses broken out by device type.|
|Stream Live Events|`adc -u "YOUR_USERNAME" -p "YOUR_PASSWORD" stream`|Stream alarm events as they happen.|
|Unsupported Devices|`adc -v -u "YOUR_USERNAME" -p "YOUR_PASSWORD" get -x`|Shows raw data for all devices on you system, including devices not supported by this integration.|
|Code Flow Debugging|`adc -d -u "YOUR_USERNAME" -p "YOUR_PASSWORD" get`|Shows debug message from pyalarmdotcomajax. Useful for determining where in the connection process a feature is breaking.|
|Help - General|`adc -h`||
|Help - `get` Command|`adc get -h`|The `get` command retrieve device states.|
|Help - `set` Command|`adc set -h`|The `set` command changes device settings. It currently only works for Skybell HD doorbells.|
|Turn off Skybell HD's indoor chime|`adc -u "YOUR_USERNAME" -p "YOUR_PASSWORD" set -i 634798620-3745 -s indoor-chime-on -k False`|Assumes Skybell HD's Alarm.com ID is `634798620-3745`. See the [pyalarmdotcomajax README](https://github.com/pyalarmdotcom/pyalarmdotcomajax#device-support-configuration) for more `set` commands.|

# Capturing POST data in Chrome

1. In Chrome, go to the page where you're being asked to perform an action.
2. Press Ctrl+Shift+J (Windows/Linux) or Cmd+Option+J (Mac) to open the DevTools console.
3. Click on the "Network" tab:

	> <img src="https://github.com/pyalarmdotcom/alarmdotcom/assets/466460/c7a3212a-a21f-4c12-b10e-e74a4587bb5b"/>

4. Make sure that "Preserve Log" is checked:

	> <img src="https://github.com/pyalarmdotcom/alarmdotcom/assets/466460/a7cb39d1-6616-4684-8219-e834720fb444"/>

5. Do the action that you're being ask to perform (e.g.: save device settings). You'll see new entries appear in the bottom left pane of the Network tab.
6. Find the entry with the data from your request and click on it. This should be one of the first entries to appear after you took the action in the last step. You can use the "name" field in the bottom left pane and the Payload tab in the bottom right pane to confirm that you've found the request. The Payload tab should show some of the settings / form data that you submitted.
7. In the Payload tab, right click on the row immediately below "Request Payload", then click "Copy Object":

	> <img src="https://github.com/pyalarmdotcom/alarmdotcom/assets/466460/4ae9dd28-4ff6-4106-a9bc-035fdb4e3d83"/>

8. Paste what you've copied back into the GitHub post.


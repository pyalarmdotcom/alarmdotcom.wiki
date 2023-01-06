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

Adding the following to Home Assistant's `configuration.yaml` file, then reboot:

```yaml
logger:
  default: warn
  logs:
    custom_components.alarmdotcom: debug
    pyalarmdotcomajax: debug
```
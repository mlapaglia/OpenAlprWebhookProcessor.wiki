# Camera Configuration
This project currently only supports Hikvision cameras that use `Digest` authentication. On newer firmwares this is an option that can be enabled.

* Enable Digest authentication
* ![image](https://user-images.githubusercontent.com/4184746/103427039-184aec00-4b8c-11eb-9a86-fac6356aa384.png)

* While on the overlay screen, click `Save` with the debugger window open to intercept the call made
* ![image](https://user-images.githubusercontent.com/4184746/103427080-59430080-4b8c-11eb-8067-eda3f11c29b3.png)

The URL (in this case http://192.168.2.9/ISAPI/System/Video/inputs/channels/1/overlays) is the address that will be used to update the overlay automatically.

In the camera's web UI position the elements where desired, currently the service only populates the fields, it does not position them on the overlay.
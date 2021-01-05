## Webhook Setup
* On the `WebHooks Configuration` page, enter the IP address and port to reach the service. The address is simply `http://address:dockerport/webhooks`
* ![image](https://user-images.githubusercontent.com/4184746/103427160-03228d00-4b8d-11eb-8ade-77d9f245cf5c.png)

Once the service is running clicking `Test Webhooks` should result in a 200 `test successful` message if it can contact the service correctly.

## Camera IDs
* The services uses the OpenALPR Camera ID to identify each camera in the webhooks sent from the server. The unique ID for each camera is found under the Agents screen of the web server
* ![image](https://user-images.githubusercontent.com/4184746/103427209-614f7000-4b8d-11eb-8fed-62f4e46f626f.png)
Copy these into the `appsettings.json` for each camera, making sure the IP address matches the ID (106232742 in this example).
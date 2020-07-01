## Authentication

#### Create credentials for the Google AdSense API
To get started, head to the [Google Developers Console](https://console.developers.google.com/project) and create a new project. Then complete the following steps:

<br>

#### OAuth Consent Screen Setup
1. After creating the new project, go to the [OAuth consent screen](https://console.developers.google.com/apis/credentials/consent) section. Make sure you are managing the correct project.
2. For User Type select External, although depending on your account type you may wish to select Internal.
3. Enter an Application Name
4. Add the domain of your website or test environment into the Authorized domains field.
5. Save.

#### Credentials Setup
1. Head to the [Credentials](https://console.developers.google.com/apis/credentials) section of the Google Developers Console.
2. Click the button `+ Create Credentials` and select `OAuth client ID`
3. For Application type select Web Application from the dropdown list.
4. Give it a name or leave it as default.
5. Under Authorized redirect URIs, click `+ Add URI`
6. Enter `http(s)://<yourdomain>/plugin/adsense/capture` and press enter key.
7. Save.
7. After creating your credentials, copy the client id and client secret and add them to your kirby config.php.

#### Enable API
1. Head to the [Dashboard](https://console.developers.google.com/apis/dashboard) section of the Google Developers Console.
2. Click the button `+ Enable APIs and Services` and search for `AdSense Management API`
3. Select `AdSense Management API` and click `Enable`

<br>

And that's it, you should be ready to go.
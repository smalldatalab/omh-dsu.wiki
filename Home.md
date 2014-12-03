This version of Open mHealth (omh) DSU allows a user to implicitly sign-up using Google Identity, and allows an app, authenticated through OAuth, to write data to it. The following guide goes through the necessary process for a mobile app (referred to as "app" below) to integrate with the DSU. A mobile app will need an OAuth Client ID and Secret to interact with the DSU. Please consult the DSU admin if you haven't got one. A running DSU instance is available at https://lifestreams.smalldata.io/dsu/ for testing.

# User Sign-In and OAuth Procedure
There ae two ways to sign in DSU: 1) Using **One-time Authorization Code**, or 2) **WebView-based** Sign-In. Both ways are introduced below. However, The former one is preferred as it does not require the user to enter their Google account name and password.

## Sign-In Using One-time Authorization Code (Simpler Way!)
* This sign-in procedure signs in the DSU using the **One-Time Authorization Code** returned by the Google API on the phone. An example code snippet for Android is available at [here](https://gist.github.com/changun/cb34a82e909e12adfb43).
* The app should connect to the Google API on the phone and obtain a One-Time Auth Code for **Server-side API access** following the instructions: [iOS](https://developers.google.com/+/mobile/ios/sign-in#enable_server-side_api_access_for_your_app), [Android](https://developers.google.com/+/mobile/android/sign-in#enable_server-side_api_access_for_your_app).
* You will need both the app's google client id and the **DSU's client id** in obtaining the code (the app's client id is optional in Android, but is required in iOS):
  * The DSU server's Google Client ID is: ````48636836762-mulldgpmet2r4s3f16s931ea9crcc64m.apps.googleusercontent.com```` 
  * The scope in use is: ````email https://www.googleapis.com/auth/userinfo.profile````
* Obtain the one-time authorization code following the instructions, and send a GET request to the following url relative to the root url of the DSU:
```` http
/google-signin?code=fromApp_{OBTAINED_AUTH_CODE}&client_id={YOUR_DSU_CLIENT_ID}
````
* **with header:**
  * **Authorization**: 
````Basic {Base64-Encoded YOUR_DSU_CLIENT_ID:YOUR_DSU_CLIENT_SECRET}````. 


* Note that the client ID here is the app's client ID **granted by the DSU**, not the app's google client id. Same for the client secret.  The "client_id:client_secret" part of the header should be encoded in Base64. For example, a client whose ID = "android-app" and Secret = "secret" should set the header as *"Basic YW5kcm9pZC1hcHA6c2VjcmV0"*

For Example,
```` http
https://lifestreams.smalldata.io/dsu/google-signin?code=fromApp_4/9EYtJysZFBjUm1r9408N-CSuF-Pg4-VIW3HzPAUgXj4.Ug2yEoFCd54UgtL038sCVnsxIJ3ykwI&client_id=android-app
````


* The DSU will return the access token in JSON as follows:
```` json
{
    "access_token": "ceb1c6de-ab22-473e-8e3f-65879fa5053b",
    "token_type": "bearer",
    "refresh_token": "72ef37d2-0220-4579-b675-539b8fd90297",
    "expires_in": 43199,
    "scope": "write_data_points"
}
````
* Store the access token and refresh token at somewhere as it is needed in uploading data to DSU. 


## Sign-In Using One-time Authorization Code
* This sign-in procedure signs in the DSU using the **One-Time Authorization Code** returned by Google. An example code snippet for Android is available at [here](https://gist.github.com/changun/cb34a82e909e12adfb43).
* The app should connect to the Google Sign-In API and enable the **Server-side API access** following the instructions: [iOS](https://developers.google.com/+/mobile/ios/sign-in#enable_server-side_api_access_for_your_app), [Android](https://developers.google.com/+/mobile/android/sign-in#enable_server-side_api_access_for_your_app).
* The DSU server's Google Client ID is: ````48636836762-9p082qvhat6ojtgnhn4najkmkuolaieu.apps.googleusercontent.com```` 
* The scope in use is: ````email https://www.googleapis.com/auth/userinfo.profile````
* Obtain the one-time authorization code following the instructions, and send a GET request to the following url relative to the root url of the DSU **(with Cookie enabled)**:
```` http
/auth/google?code=fromApp_{OBTAINED_AUTH_CODE}
````
For Example: 
```` http
https://lifestreams.smalldata.io/dsu/auth/google?code=fromApp_4/9EYtJysZFBjUm1r9408N-CSuF-Pg4-VIW3HzPAUgXj4.Ug2yEoFCd54UgtL038sCVnsxIJ3ykwI
````

* If the above request succeeded, you should be redirected to the root url of the dsu. If you are instead redirected to the Google Authorization page, it means something went wrong.
* Send a **GET** request to the following url to obtain a auth code for DSU. Remember to disable the **Follow-Redirection** in your HttpClient as we need to intercept the dsu auth code:
```` http
/oauth/authorize?client_id={YOUR_DSU_CLIENT_ID}&response_type=code
````
* Check the **Location** header in the response, it should be something like:
```` http
oauth://callback#code={DSU_AUTH_CODE}
````
* Finally, extract the DSU_AUTH_CODE from the uri and exchange the auth code for the **access token** by sending a **POST** request to ````/oauth/token```` with the following parameters:
    * Headers
        * **Authorization**: "Basic {Base64-Encoded CLIENT_ID:CLIENT_SECRET}". For example, a client whose ID = "android-app" and Secret = "secret" should set the header as *"Basic YW5kcm9pZC1hcHA6c2VjcmV0"*
    * POST Parameters
        * **code**: the returned DSU Auth code.
        * **grant_type**: should always be *"authorization_code"*.
* The DSU will return the access token in JSON as follows:
```` json
{
    "access_token": "ceb1c6de-ab22-473e-8e3f-65879fa5053b",
    "token_type": "bearer",
    "refresh_token": "72ef37d2-0220-4579-b675-539b8fd90297",
    "expires_in": 43199,
    "scope": "write_data_points"
}
````
* Store the access token and refresh token at somewhere as it is needed in uploading data to DSU. 


## Sign-In Using WebView
* Once the app is installed, the app should prompt the user with a view containing a "Sign in with Google" button (you can choose the style/size that fit the app at [Google Branding Guide](https://developers.google.com/+/branding-guidelines)):
     ![Google Sign-In Button](https://developers.google.com/+/images/branding/sign-in-buttons/Red-signin_Long_base_44dp.png)
* When user clicks the button, create a **WebView** pointing to the following url (relative to the root URL of the DSU):
```` http
/oauth/authorize?client_id={YOUR_CLIENT_ID}&response_type=code
````
For example: ````https://lifestreams.smalldata.io/dsu/oauth/authorize?client_id=pamAndroidClient&response_type=code````
* The page will take the user through Google Sign-In process. If the sign-in **succeeded**, the WebView will be redirected to the location:
```` http
oauth://callback#code={OAUTH_CODE}
````
, or if the sign-in **failed**, to the location: 
```` http
oauth://callback?error={ERROR_MSG}
````
* When the sign-in succeeded, the app can exchange the code for an **access token** by sending a **POST** request to ````/oauth/token```` with the following parameters:
    * Headers
        * **Authorization**: "Basic {Base64-Encoded CLIENT_ID:CLIENT_SECRET}". For example, a client whose ID = "android-app" and Secret = "secret" should set the header as *"Basic YW5kcm9pZC1hcHA6c2VjcmV0"*
    * POST Parameters
        * **code**: the returned OAuth code.
        * **grant_type**: should always be *"authorization_code"*.
* The DSU will return the access token in JSON as follows:
```` json
{
    "access_token": "ceb1c6de-ab22-473e-8e3f-65879fa5053b",
    "token_type": "bearer",
    "refresh_token": "72ef37d2-0220-4579-b675-539b8fd90297",
    "expires_in": 43199,
    "scope": "write_data_points"
}
````
* Store the access token and refresh token at somewhere as it is needed in uploading data to DSU. 

# Refresh Access Token and Check Token
* If the token expired, the app can **refresh** the token by sending a POST request to ````/oauth/token```` with the following parameters:
    * Headers
        * **Authorization**: "Basic {Base64-Encoded CLIENT_ID:CLIENT_SECRET}"
    * POST Parameters
        * **refresh_token**: the refresh token return in the last step.
        * **grant_type**: should always be *"refresh_token"*.

* You can also check the validity of an access token by send a GET request to ````/oauth/check_token?token={ACCESS_TOKEN}````

# Upload Data to DSU
* The access token granted in the last section should contain the "write_data_points" scope that allows the app to write data to DSU. The data write endpoint is at ````/dsu/dataPoints```` (e.g. ````https://lifestreams.smalldata.io/dsu/dataPoints````). An app can send a POST request to the endpoint with the following parameters:
    * Headers
        * **Authorization**: "Bearer {ACCESS_TOKEN}".
    * Request Body should contains a data point conforming to the [OMH data point format](http://www.openmhealth.org/developers/schemas/). e.g.:

        ```` json
        {
        "header": {
            "id": "foo1",
            "creation_date_time": "2013-02-05T07:25:00Z",
            "schema_id": {
                "namespace": "omh",
                "name": "physical-activity",
                "version": "1.0"
            },
            "acquisition_provenance": {
                "source_name": "RunKeeper",
                "modality": "sensed"
            }
        },
        "body": {
            "activity_name": "walking",
            "distance": {
                "value": 1.5,
                "unit": "mi"
            },
            "reported_activity_intensity": "moderate",
            "effective_time_frame": {
                "time_interval": {
                    "date": "2013-02-05",
                    "part_of_day": "morning"
                }
            }
        }
        }
        ````
* If the write succeeded, the dsu will respond with Status Code 201 (Created)
* If there is a conflict in data point id. Status Code 419 (Conflict) will be responded.
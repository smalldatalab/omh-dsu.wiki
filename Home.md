This version of Open mHealth (omh) DSU allows a user to implicitly sign-up using Google Identity, and allows an app, authenticated through OAuth, to write data to it. The following guide goes through the necessary process for a mobile app (referred to as "app" below) to integrate with the DSU. A mobile app will need an OAuth Client ID and Secret to interact with the DSU. Please consult the DSU admin if you haven't got one. A running DSU instance is available at https://lifestreams.smalldata.io/dsu/ for testing.

# User Sign-In and OAuth Procedure
* Once the app is installed, the app should prompt the user with a view containing a "Sign in with Google" button (you can choose the style/size that fit the app at [Google Branding Guide](https://developers.google.com/+/branding-guidelines)):
     ![Google Sign-In Button](https://developers.google.com/+/images/branding/sign-in-buttons/Red-signin_Long_base_44dp.png)
* When user clicks the button, create a **WebView** pointing to the following url (relative to the root URL of the DSU):
```` http
/oauth/authorize?client_id={YOUR_CLIENT_ID}&response_type=code
````
For example: ````https://lifestreams.smalldata.io/dsu/oauth/authorize?client_id=pamAndroidClient&response_type=code````
* The page will take the user through Google Sign-In process. If the sign-in **succeeded**, the WebView will be redirected to the location:
```` http
oauth://callback?code={OAUTH_CODE}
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
* Store the access token at somewhere as it is needed in uploading data to DSU. If the token expired, the app can **refresh** the token by sending a POST request to ````/oauth/token```` with the following parameters:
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
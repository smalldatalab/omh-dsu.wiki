This version of Open mHealth DSU allows users to sign-in using their Google account, and allows an app, authenticated through OAuth, to upload or query data. This wiki page goes through the necessary process for a mobile app (referred to as "app" below) to integrate with the DSU. A mobile app will need an OAuth Client ID and Secret to interact with the DSU. Please consult the DSU admin if you haven't got one already. A running DSU instance is available at https://lifestreams.smalldata.io/dsu/ for testing.

# Mobile User Sign-In and OAuth Procedure
* Once the app is installed, the app should prompt the user with a view containing a "Sign in with Google" button (you can choose the style/size that fit the app at [Google Branding Guide](https://developers.google.com/+/branding-guidelines)):
     ![Google Sign-In Button](https://developers.google.com/+/images/branding/sign-in-buttons/Red-signin_Long_base_44dp.png)
* When user clicks the button, sign the user into DSU. There are two ways to implement DSU sign-in: 
   * 1) Using **Google Access Token**
   * 2) Using **One-time Authorization Code**
   * 3) Using **WebView-based** Sign-In. The former is usually preferred since it does not require the user to enter their Google account name and password, and is the safest. Both of these approaches are described below:

## Sign-In Using Google Access Token (**recommended**)
* The following guide describes the procedure of signing in the DSU using the **Google Access Token** returned by Google API.
* The app should connect to the Google API and obtain the access token for the ***"email"*** scope. Please follow the instructions of your platform: [iOS](https://developers.google.com/+/mobile/ios/sign-in), [Android](https://developers.google.com/+/mobile/android/sign-in)
* Send a POST request to the following endpoint on DSU (relative to the root url of the DSU):
```` http
/google-signin
````
* **with the form parameters:**
  * **client_id**:  Your DSU Client ID
  * **client_secret**: Your DSU Client Secret 
  * **google_access_token**: Google access token

* Note that the client ID here is the app's DSU client ID/secret **granted by the DSU**, not the app's google client id. 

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
* Store the access token and refresh token at somewhere as it is needed in query/uploading data to DSU. 




## Sign-In Using One-Time Authorization Code
* The following guide describes the procedure of signing in the DSU using the **One-Time Authorization Code** returned by Google API.
* The app should connect to the Google API and obtain a One-Time Auth Code for **Server-side API access**. Please follow the instructions for your platform: [iOS](https://developers.google.com/+/mobile/ios/sign-in#enable_server-side_api_access_for_your_app), [Android](https://developers.google.com/+/mobile/android/sign-in#enable_server-side_api_access_for_your_app).
* You will need both **your own app's google client id** and the **DSU's google client id** when obtaining the code (the app's client id is optional in Android, but is required in iOS):
  * The test DSU server's Google Client ID is: ````48636836762-mulldgpmet2r4s3f16s931ea9crcc64m.apps.googleusercontent.com```` 
  * The scope in use is: ````email https://www.googleapis.com/auth/userinfo.profile````
* Obtain the one-time authorization code following the instructions, and send a GET request to the following endpoint on DSU (relative to the root url of the DSU):
```` http
/google-signin?code=fromApp_{OBTAINED_AUTH_CODE}&client_id={YOUR_DSU_CLIENT_ID}
````
* **with header:**
  * **Authorization**: 
````Basic {Base64-Encoded YOUR_DSU_CLIENT_ID:YOUR_DSU_CLIENT_SECRET}````. 

* Note that the client ID here is the app's client ID **granted by the DSU**, not the app's google client id you used in obtaining the One-Time Auth Code. Same for the client secret.  The "client_id:client_secret" part of the Authorization header should be encoded in Base64. For example, for client ID: "android-app" and client secret: "secret", the header should be *"Basic YW5kcm9pZC1hcHA6c2VjcmV0"*

The request should look something like this:
```` http
GET /dsu/google-signin?code=fromApp_12345678&client_id=org.example.client HTTP/1.1
Host: lifestreams.smalldata.io
Authorization: Basic YW5kcm9pZC1hcHA6c2VjcmV0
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
* Store the access token and refresh token at somewhere as it is needed in query/uploading data to DSU. 


## Sign-In Using WebView
* When user clicks the "Sign-In with Google" button, create a **WebView** pointing to the following url (relative to the root URL of the DSU):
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
* Store the access token and refresh token at somewhere as it is needed in query/uploading data to DSU. 

# Web Application Sign-In and OAuth Procedure
*  If you are building a web app, before you proceed, please let the DSU admin know the URL where your web app would like to receive the authorization code (i.e. the redirect_url of your app. localhost is fine). The DSU will redirect the user back to that URL with the authorization code appended, which you can use to exchange for the access token.

* Redirect users to the following url (relative to the root URL of the DSU):
```` http
/oauth/authorize?client_id={YOUR_CLIENT_ID}&response_type=code
````
For example: ````https://lifestreams.smalldata.io/dsu/oauth/authorize?client_id=webApp1&response_type=code````
* The page will take the user through Google Sign-In process. If the sign-in **succeeded**, the user will be redirected to the location:
```` http
https://{YOUR_REDIRECT_URL}?code={OAUTH_CODE}
````
, or if the sign-in **failed**, to the location: 
```` http
https://{YOUR_REDIRECT_URL}?error={ERROR_MSG}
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
* Store the access token and refresh token at somewhere as it is needed in query/uploading data to DSU. 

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
* If there is a conflict in data point id. Status Code 409 (Conflict) will be responded.

# Query Data Points
* The data read endpoint is at ````/dsu/dataPoints```` (e.g. ````https://lifestreams.smalldata.io/dsu/dataPoints````). An app can send a GET request to query the data points of a specific schema with the following parameters. Note that the results are always ordered by the *createion_date_time*:
    * Headers
        * **Authorization**: "Bearer {ACCESS_TOKEN}".
    * GET Parameters
        * **schema_namespace**: the namespace of the schema (e.g. "omh")
        * **schema_name**: the name of the schema (e.g. "physical-activity")
        * **schema_version**: the schema version (e.g. "1.0")
        * **created_on_or_after** (optional): an ISO8601 datetime
        * **created_before** (optional): an ISO8601 datetime
        * **skip** (optional): Number of records to skip
        * **limit** (optional, default=100): Maximun number of records to return
* Sample query results
```json
[
  {
    "header": {
      "id": "foo1",
      "schema_id": {
        "namespace": "omh",
        "name": "physical-activity",
        "version": {
          "major": 1,
          "minor": 0,
          "qualifier": {
            "present": false
          }
        }
      },
      "creation_date_time": "2013-02-05T07:25Z",
      "acquisition_provenance": {
        "present": true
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
  },
  {
    "header": {
      "id": "foo12",
      "schema_id": {
        "namespace": "omh",
        "name": "physical-activity",
        "version": {
          "major": 1,
          "minor": 0,
          "qualifier": {
            "present": false
          }
        }
      },
      "creation_date_time": "2013-02-04T23:25Z",
      "acquisition_provenance": {
        "present": true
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
]
```
# Common Data Streams:
* The following are the schema IDs of data streams currently available in the DSU in *namespace*:*name*:*version* format
   * Mobility (Processed Data)
      * **Mobility Daily Summary** cornell:mobility-daily-summary:1.0
      * **Mobility Daily Segments** cornell:mobility-daily-segments:1.0
   * Mobility (Raw Sensor Data)
      * **Android Mobility Sensor Data** omh:mobility:1.0
      * **Android Location Sensor Data** omh:location:1.0
      * **iOS Sensor Data** cornell:mobility-stream-iOS:1.0
   * PAM
      * **iOS PAM** cornell:photographic-affect-meter-scores:1.0
      * **Android PAM** omh:pam:1.0
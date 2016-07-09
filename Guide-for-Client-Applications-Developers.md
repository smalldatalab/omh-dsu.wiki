# Client Application Authentication
*  Ohmage-OMH authenticate a client application using OAuth protocol. Before you proceed, make sure you have acquired the OAuth client id and secret for your app.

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
        * **Authorization**: "Basic {Base64-Encoded CLIENT_ID:CLIENT_SECRET}". For example, a client whose ID = "android-app" and Secret = "secret" should set the header as:
             * `"Basic " + base64Encode("android-app" + ":" + "secret")`, which is "Basic YW5kcm9pZC1hcHA6c2VjcmV0"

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
        * **Content-Type**: "application/json".
    * Request Body should contain a data point conforming to the [OMH data point format](http://www.openmhealth.org/documentation/#/schema-docs/overview). e.g.:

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
* Sample code for jquery:
```javascript
$.ajax({
    type: 'POST',
    url: "https://ohmage-omh.smalldata.io/dsu/dataPoints",
    headers: {
      "Authorization": "Bearer [OAUTH_ACCESS_TOKEN]",
    },
    data: JSON.stringify({
      "header": {
 	  "id":"[UNIQUE ID FOR THE DATAPOINT]",
          "creation_date_time": "2015-09-25T12:20:19-04:00",
          "schema_id": {
              "namespace": "omh",
              "name": "yadl-monthly-survey",
              "version": "1.0"
          },
          "acquisition_provenance": {
              "source_name": "YADL",
              "modality": "self-reported"
          }
      },
      "body": {
          "activity_name": ["walking","jumping"],
          "activity_image": ["sleeping", "commuting"]
      }
    }),
    contentType: "application/json",
    success: function() {
    console.log('Good');
  },
  error: function(e, status, error) {
    console.log(e);
  }
})
```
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
        * **chronological** (optional): the sorting order in time (**asc** or desc)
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
* Sample Jquery
``` javascript
    $.ajax({
        method: "GET",
        headers: {
            "Authorization": "Bearer [OAUTH_ACCESS_TOKEN]"
        },
        url: "https://ohmage-omh.smalldata.io/dsu/dataPoints",
        data: { schema_namespace: "omh", schema_name: "physical-activity", schema_version:"1.0"},
        success: function(result) {
            console.log(result);
        },
        error: function(e, status, error) {
            console.log(e);
        }

    })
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
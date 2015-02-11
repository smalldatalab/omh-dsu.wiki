# Mobility Summary Data
   * A typical mobility summary data point will look like as follow:

     ```javascript
{
          "_class" : "org.openmhealth.dsu.domain.DataPoint",
          "user_id" : "google:1169870929889876212",
          "header" : {
                    "_id" : "Mobility-Daily-Summary-google:1169870929889876212-2015-01-10",
                    "schema_id" : {
                              "name" : "mobility-daily-summary",
                              "version" : {
                                        "major" : 1,
                                        "minor" : 0
                              },
                              "namespace" : "cornell"
                    },
                    "creation_date_time" : "2015-01-10T00:00:00.000-07:00",
                    "acquisition_provenance" : {
                              "source_name" : "Mobility-DPU-v1.0-iOS",
                              "modality" : "COMPUTED"
                    }
          },
          "body" : {
                    "active_time_in_seconds" : 1509,
                    "walking_distance_in_km" : 0.5490813755514163,
                    "date" : "2015-01-10",
                    "home" : {
                              "latitude" : 40.741934,
                              "longitude" : -74.004897
                    },
                    "leave_home_time" : "2015-01-10T11:13:02.000-07:00",
                    "max_gait_speed_in_meter_per_second" : 1.2446344896735062,
                    "return_home_time" : "2015-01-10T21:12:48.000-07:00",
                    "geodiameter_in_km" : 0.288981681980223,
                    "coverage" : 0.8058333333333333,
                    "time_not_at_home_in_seconds" : 30488
          }
}
```
   * Most feilds are self-explaining. However, the home, time leave/return time, and time_not_at_home features are not always available if the algorithm can't tell the home location from the data.
   * You should use the coverage field to filter out inaccurate information. For example, when the coverage is lower than 60%, many fields' information tend to be inaccurate.
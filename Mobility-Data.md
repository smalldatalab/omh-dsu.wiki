# Introduction
   * The raw mobility data collected by the phones tend to be messy and contain many errors. ***Mobility DPU*** is designed to process the raw data and generate more meaningful information. It generates two kinds of data in sequence: **Daily Mobility Segments** and **Daily Summary**, both of which are accessible via ohmage-omh DSU.

## Daily Mobility Segments
   * Mobility DPU (Data Processing Unit) uses a Hidden Markov Chain model to *smooth* out the potentially spurious mobility samples. This model tends to favor longer consecutive mobility states. For example, a sequence of "in_vehicle-***on_foot***-in_vehicle-in_vehicle" samples would be rectified to be "in_vehicle-in_vehicle-***in_vehicle***-in_vehicle". The consecutive same mobility states will be merged into **Mobility Segments**. For example, a 10-minute *on_foot* segment means the user had been in the walking or running state for 10 minutes. Finally, the DPU will group the same day's mobility segments into a data entry. Each entry returned by the ohmage-omh DSU will contain one day's segments.
   
   The following is a sample mobility segment where the user was **on_foot** for 425 seconds.
	``` javascript
	{
	  "start": "2015-01-01T12:40:46.000+07:00",
	  "end": "2015-01-01T12:47:51.000+07:00",
	  "median-location": {
	    "latitude": 40.79783999022927,
	    "longitude": -74.06631608171467
	  },
	  "displacement-speed": 0.05088603958262119,
	  "duration-in-seconds": 425,
	  "inferred-activity": "on_foot",
	  "distance": 0.021626566822614005,
	  "locations": [
	    {
	      "timestamp": "2015-01-01T12:41:49.000+07:00",
	      "location": {
	        "accuracy": 65,
	        "speed": -1,
	        "longitude": -74.0661107107519,
	        "bearing": -1,
	        "latitude": 40.79781466645194,
	        "horizontal_accuracy": 65,
	        "vertical_accuracy": 10,
	        "altitude": 323.7160339355469
	      }
	    },
	    {
	      "timestamp": "2015-01-01T12:41:50.000+07:00",
	      "location": {
	        "accuracy": 65,
	        "speed": -1,
	        "longitude": -74.06622890849866,
	        "bearing": -1,
	        "latitude": 40.79790233725791,
	        "horizontal_accuracy": 65,
	        "vertical_accuracy": 10,
	        "altitude": 323.6786499023438
	      }
	    },
	    {
	      "timestamp": "2015-01-01T12:42:50.000+07:00",
	      "location": {
	        "accuracy": 65,
	        "speed": -1,
	        "longitude": -74.06631901118465,
	        "bearing": -1,
	        "latitude": 40.79783999022927,
	        "horizontal_accuracy": 65,
	        "vertical_accuracy": 10,
	        "altitude": 323.5496520996094
	      }
	    },
	    {
	      "timestamp": "2015-01-01T12:42:50.000+07:00",
	      "location": {
	        "accuracy": 65,
	        "speed": -1,
	        "longitude": -74.06631608171467,
	        "bearing": -1,
	        "latitude": 40.79781183221944,
	        "horizontal_accuracy": 65,
	        "vertical_accuracy": 10,
	        "altitude": 323.68310546875
	      }
	    }
	  ],
	  "data": [
	    {
	      "activity": [
	        "walk",
	        "high"
	      ],
	      "timestamp": "2015-01-01T12:40:46.000+07:00"
	    },
	    {
	      "activity": [
	        "still",
	        "medium"
	      ],
	      "timestamp": "2015-01-01T12:42:50.000+07:00"
	    },
	    {
	      "activity": [
	        "walk",
	        "high"
	      ],
	      "timestamp": "2015-01-01T12:47:51.000+07:00"
	    }
	  ]
	}
	```
## Daily Summary
   * After generating the mobility segments, the DPU will further summarize these segments and generate a mobility summary for each day's data.
   * A typical mobility summary data point will look like the sample below. Most fields are self-explaining. However, the home, time leave/return time, and time_not_at_home features are not always available if the algorithm can't tell the home location from the data.
   * You should use the **coverage** field to filter out inaccurate information. For example, when the coverage is lower than 60%, many fields' information tend to be inaccurate.

```javascript
	{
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
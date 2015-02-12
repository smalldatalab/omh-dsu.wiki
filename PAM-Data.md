## PAM Data Description
* **PAM**, standing for *Photographic Affect Meter*, is invented by *Pollak, JP, Adams, and P, Gay*. It measures the users' valence and arousal by asking them to, from a set of images, choose one that best capturing their feeling at the moment (see [paper](http://dl.acm.org/citation.cfm?id=1979047)). 

* Based on the characteristics of the chosen image, the app will compute an affect sample shown below. See this [document](http://resources.cornellhci.org/pam/README.txt) for the definitions of these values.

```json
{
  "_id": "F9EEAD2B-78C3-4F39-A6B4-240441F5732F",
  "_class": "org.openmhealth.dsu.domain.DataPoint",
  "user_id": "google:8888888888888888888",
  "header": {
    "_id": "F9EEAD2B-78C3-4F39-A6B4-240441F5732F",
    "schema_id": {
      "namespace": "cornell",
      "name": "photographic-affect-meter-scores",
      "version": {
        "major": 1,
        "minor": 0
      }
    },
    "creation_date_time": "2015-01-05T05:33:02Z",
    "acquisition_provenance": {
      "source_name": "PAM-iOS-1.0",
      "modality": "SELF_REPORTED"
    }
  },
  "body": {
    "affect_arousal": 4,
    "negative_affect": 8,
    "positive_affect": 12,
    "effective_time_frame": {
      "date_time": "2015-01-05T12:33:02+07:00"
    },
    "affect_valence": 3,
    "mood": "excited"
  }
}
```
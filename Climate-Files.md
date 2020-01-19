# Introduction

Climate files are JSON structures consumed by python/climate_controller.py.  

# Sample File
```
{
"id": "pfc_stable_grow",
  "format": "flexformat",
  "version": "1.0",
  "seeds": ["basil", "http://www.edenbrothers.com/store/sweet_basil_seeds.html"],
  "plant_type": ["basil", "warm"],
  "certified_by": ["Peter Konjoian"],
  "optimization": ["general"],
  "author": "Jake Rye",
  "rating": 0,
  "downloads": 0,
  "date_created": "2017-08-10",
  "phases": [
    { "name": "growth",
      "cycles": 28,
      "time_units" : "hours",
      "step":
        { "air_temperature": [
            {"start_time": 0, "end_time": 22, "value": 25},
            {"start_time": 22, "end_time": 23, "value": 18.3}],
          "light_intensity": [
            {"start_time": 0, "end_time": 22, "value": 1},
            {"start_time": 22, "end_time": 23, "value": 0}],
          "air_flush": [
            {"start_time": 0, "end_time": 22, "interval": 2, "duration":1}]
      }
    }
  ]
}
```

## start_time, end_time
Can be specified as hours only (e.g. "start_time": 3) or as hours and minutes (e.g. "start_time": "03:15")

## Light Control Examples

Turn the lights on at 3:00 pm and turn them off at 9:00 am.

```
"light_intensity": [
            {"start_time": 0, "end_time": 8, "value": 1},
            {"start_time": 9, "end_time": 14, "value": 0},
            {"start_time": 15, "end_time": 23, "value": 1}],
```

Or
```
"light_intensity": [
            {"start_time": "0:00", "end_time": "8:59", "value": 1},
            {"start_time": "9:00", "end_time": "14:59", "value": 0},
            {"start_time": "15:00", "end_time": "23:59", "value": 1}],
```

Turn the light on for 1 minute and off for 1 minute all day:
```
"light_intensity": [
   {"start_time": "0:00", "end_time": "23:59", "interval": 2, "duration":1, "units":"minutes"}
]
```

Turn the light on for 1 second and off for 1 second all day. Notice the use of the optional units attribute which can be specified as either minutes or seconds.  If the units attribute is not specified then the system
defaults to minutes.
```
"light_intensity": [
   {"start_time": "0:00", "end_time": "23:59", "interval": 2, "duration":1, "units":"seconds"}
]
```
## air_flush
During the interval of the day defined by start_time and end_time turn the fan on for _duration_ minutes every _interval_ minutes. So for example if you wanted to turn the fan on for two minutes every 15 minutes from 6 am till 10 pm you would use the following step:

```
 "air_flush": [
            {"start_time": 6, "end_time": 22, "interval": 15, "duration":2}]
```
## Rough overview over the database schema
![Schema](https://raw.githubusercontent.com/mysmartgrid/msg-prototype-2/master/wiki/userdb.png)

The user database stores devices, sensors and measurements depending on the currently associated user. It is not possible to store anything without an associated user.
Dropping a user, device or sensor from the database will cascade to all associated entities, i.e. dropping a user will delete everything down to all measurements belonging to that user.

## Measurements
Measurements should be inserted into the measure_raw table in the raw they are output from the sensor.
Those can then be aggregated by the `do_aggregate()` function in the database to averages of fixed time intervals.
This will delete all values from the measurement_raw table and insert them as sum of all values and count of the values for a time interval into the measure_aggregated_<time interval> table for that time interval.

This also works for nonlinear increasing timestamps. A possible conversion factor stored for the sensor has no impact to measurement store, it is applied later in the back-end.
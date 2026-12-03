# Release notes

Newest first. Written for the person using the app. **Everything here is public.**

---

## 0.1.0 — first release (beta)

**What it does.** One screen that turns site numbers into the geofence settings for the aircraft:

- Choose the aircraft configuration (M600 Pro, or Alta X under Part 107 or § 44807). The M600's speed is
  fixed; the Alta X's configured maximum speed can be reduced from 20 m/s, which shrinks every volume.
- Enter the target conductor height, the FG radius (home point to the farthest point of the Flight
  Geography), the tallest obstacle and the planned RTL/RTH altitude.
- **Set in GCS** shows max speed, geofence radius and altitude (metres and feet, rounded down so the
  fence sits inside the Operational Volume), breach action and RTL altitude.
- **Record** shows the values for the Mission Planning Worksheet: FG ceiling, Contingency Volume,
  Operational Volume, Ground Risk Buffer and ground footprint.
- **Share summary** sends the same values as text.

**It stops you when** the RTL altitude does not clear the FG ceiling or the tallest obstacle, sits above
the geofence as you will set it, or exceeds 400 ft AGL; when the FG ceiling exceeds 400 ft; or when an
input is missing. GCS values are withheld until every STOP is resolved. A geofence ceiling above 400 ft
is flagged for checking.

**Also:** Inside/Outside display profiles for hangar and sunlight; values kept between launches with a
"restored" notice; New site clears the site values; the app checks for updates on launch.

**Known limits:** the map, GPS position capture and weather are not in this version.

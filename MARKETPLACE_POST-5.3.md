![Garmin|225x225](upload://nYLhO62XO3eK0dRnwa5WTQoKhc2.png)

**This is the beta for openHAB 5.3.** On openHAB 5.0 - 5.2 use the [stable version](https://community.openhab.org/t/168851) instead.

This binding shows a Garmin inReach satellite communicator in openHAB: position, speed, elevation, messages and the SOS state, also where there is no mobile coverage. It reads Garmin's MapShare feed over HTTPS. No API key is needed, only your MapShare identifier.

openHAB 5.3 moved to Jetty 12 / Jakarta EE 10, and a binding built for 5.2 does not start there. In this version the MapShare client uses Jetty 12. It has the same features as 1.0.0.

> **Beta:** the code passes all its unit tests against openHAB 5.3.0, but it has not yet been confirmed on a running 5.3 system. Please tell me how it goes, here or [on GitHub](https://github.com/Prinsessen/openhab-inreach-binding/issues).

## What you need

1. A Garmin inReach device with an active satellite subscription
2. MapShare switched on in your Garmin account
3. Your MapShare identifier: the last part of your MapShare address

## Channels

| Channel | Type | Description |
|----|----|----|
| `position` | Location | Latitude, longitude and altitude |
| `lastUpdate` | DateTime | Time of the latest tracking point |
| `speed` | Number:Speed | Speed |
| `course` | Number:Angle | Direction of travel |
| `elevation` | Number:Length | Altitude above sea level |
| `distance` | Number:Length | Distance since the previous tracking point |
| `event` | String | Garmin's event text |
| `text` | String | The latest message sent from the device |
| `gpsFix` | Switch | ON with a valid GPS fix |
| `trackingActive` | Switch | ON when tracking data came within the last 30 minutes |
| `emergency` | Switch | ON in SOS mode |

All parameters and examples are in the [README](https://github.com/Prinsessen/openhab-inreach-binding/blob/openhab-5.3/README.md).

## Quick start

```java
Thing inreach:device:mytracker "My inReach" [ mapShareId="YourMapShareId", refreshInterval=120 ]
```

```java
Location  InReach_Position    "Position"         { channel="inreach:device:mytracker:position" }
DateTime  InReach_LastUpdate  "Last update"      { channel="inreach:device:mytracker:lastUpdate" }
String    InReach_Text        "Message [%s]"     { channel="inreach:device:mytracker:text" }
Switch    InReach_Emergency   "SOS [%s]"         { channel="inreach:device:mytracker:emergency" }
```

If your MapShare page has a password, add `password="..."` to the thing.

The binding asks Garmin at the interval you set, so a position or an SOS arrives with a delay. Do not use it as your only emergency alert.

## Coming from 5.2

Remove the old version first; do not have both installed. Things and items stay as they are.

## Resources

* **Download JAR:** [org.openhab.binding.inreach-2.0.0-beta.1.jar](https://github.com/Prinsessen/openhab-inreach-binding/releases/download/v2.0.0-beta.1/org.openhab.binding.inreach-2.0.0-beta.1.jar)
* **Release notes:** [2.0.0-beta.1](https://github.com/Prinsessen/openhab-inreach-binding/releases/tag/v2.0.0-beta.1)
* **Source code:** [github.com/Prinsessen/openhab-inreach-binding](https://github.com/Prinsessen/openhab-inreach-binding/tree/openhab-5.3)
* **License:** EPL-2.0

# How To

## Method 1: Settings UI
1. Open the graphical settings editor: <p><img width="400" alt="screenshot showing plugin settings button" src="https://user-images.githubusercontent.com/1137465/124069188-c0d9eb80-da09-11eb-9046-a8330f229f5d.png"></p>

2. Follow the instructions show on the settings page: <p><img width="400" alt="screenshot showing example graphical settings editor" src="https://user-images.githubusercontent.com/1137465/124069348-08607780-da0a-11eb-88a2-c787cbea8fc6.png"></p>

## Method 2: Edit config.json

```
{
  "platforms": [
    {
      "platform": "CarrierInfinity",
      "username": "USERNAME",
      "password": "PASSWORD,
      "holdBehavior": "activity",
      "holdArgument": "HH:MM",
      "showFanControl": True,
      "showOutdoorTemperatureSensor": False
    }
  ]
}
```

# Options
## Account Login

If you have not already done so, you need to create an account and link it to your thermostat. You can create an account at these links:
* [Carrier Infinity](https://www.myinfinitytouch.carrier.com/Account/Register)</a>
* [Bryant Evolution](https://www.myevolutionconnex.bryant.com/Account/Register)</a>
* [ICP Brands Ion](https://www.ioncomfort.com/Account/Register) (including Airquest, Arcoaire, Comfortmaker, Day&Night, Heil, Keeprite, Tempstar)

Then enter the credentials for your Infinity Touch / Evolution Connex / Ion Comfort account that is linked to your thermostat as `username` and `password`.

## Thermostats

### Controls

Enabling the `showFanControl` option will show a HomeKit fan accessory that can be used to control the fan mode of your system.

* Turning on the fan accessory puts the fan in 'Manual' mode with the selected speed (Low/Med/High).
* Turning off the fan accessory puts the fan in 'Auto' mode (when heat/cool/auto is active) or 'Off' mode (when system is off).
* Fan control changes made via HomeKit interact with the activity schedules of your thermostat based on the `holdBehavior` setting.


### Hold Behavior

Control how changes made via HomeKit interact with the activity schedules of your thermostat.

* `activity`: Changes made via HomeKit will persist until the beginning of the next scheduled activity. Then scheduled activities will resume.
* `until_x`: Changes made via HomeKit will persist until the time `HH:MM`. Then scheduled activities will resume. (Set time via `holdArgument` setting.)
* `for_x`: Changes made via HomeKit will persist for `HH:MM` from now. Then scheduled activities will resume. (Set time via `holdArgument` setting.)
* `forever`: Changes made via HomeKit will persist indefinitely. Scheduled activities will not resume until you remove the manual hold via the thermostat.

## Sensors

### Outdoor Air Temperature

Enabling the `showOutdoorTemperatureSensor` option will show a HomeKit sensor accessory that reports the outdoor air temperature seen by your system.
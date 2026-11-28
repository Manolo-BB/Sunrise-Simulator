# Sunrise-Simulator
The aim of this project is to create a sunrise simulator to replace my mobile phone as an alarm clock. It works independently, without the need for an app. A second aim is to be cheaper than the alarm clocks currently available on the market, whilst still incorporating all the features I want.

## License

This project is licensed under the CC BY-NC-SA 4.0 License.

You may use, modify and distribute this project for non-commercial purposes.
Commercial use is not permitted.

See the [LICENSE](./LICENSE) file for details.

## Features

### General
- Run on main power and a backup battery
- Permanent time display + backlight when a button is pressed (The time is updated every minute via the RTC module. The local time is updated manually)

### Alarm clock
- Set the alarm time
- Select the wake-up interval (default 30 mins)
- Choose an alarm tone (selection of 5 sounds)
- Alarm scheduling feature (weekdays/weekends)
- Ability to turn off the alarm before it ring
- Ability to set multiple alarms simultaneously

### lighting
- Switching on the light in bedside lamp mode
- Selecting easily the light 
- Selecting the brightness level

## Material
The idea is to reuse personal items rather than buying new ones; that is why some components may not be optimised. The whole project is designed to work with a 5V LED strip. A 12V one can also be used by soldering the +VCC of your led strip at the input of the DC/DC converter. 

### Hardware

| Function                       | Component                                              |          Price |
| ------------------------------ | ------------------------------------------------------ | -------------: |
| Microcontroller / Main Control | ESP32 DevKit V1                                        |          €5.99 |
| Lighting                       | WS2812B LED Strip                                      | Personal stock |
| Power Supply                   | 12 V – 1.5 A AC/DC Power Supply                        |    Second-hand |
| Power Connector                | DC Female PCB Connector                                |          €0.32 |
| Voltage Regulation             | MP1584EN Buck Converter                                |          €1.15 |
| **Audio / Alarm**              | MAX98357A Audio Amplifier                              |          €1.72 |
|                                | 4 Ω – 3 W Speaker                                      | Personal stock |
|                                | Micro SD / TF / SD Mini Card Reader – SPI, 3.3 V / 5 V |          €2.07 |
| **Display**                    | 2.9" E-Ink / E-Paper Display – SPI https://github.com/WeActStudio/WeActStudio.EpaperModule/tree/master                    |         €13.54 |
| **Backlight**                  | 2 White LEDs + Diffuser + R (100Ohm and 100kOhm) + transistor BS170                  | Personal stock |
| **Navigation**                 | Bipolar Toggle Switch                                  |          €1.50 |
|                                | 4 Momentary Push Buttons                               |          €8.53 |
| **RTC**                        | DS3231 Real-Time Clock Module                          |          €6.79 |
| **Power Path Controller**      | MCP73871                                               |          €4.90 |
|                                | 18650 Battery                                      |         €12.90 |
|                                | Battery Adapter                                        |          €1.02|
| **Packaging**      | Metal box                                               |          Second-hand |
|                                | Diffuser                                      |       Second-hand |
|| **Total**                                              |      **€62.42** |

### Software

All configuration files are in the [src](./src) folder. 

All 3D files designed for this project are in the [3D](./3D) folder and are designed specifically for the packaging but can be reused.

## Advertissment

Be carefull that VCC_5V of the led strip is not the same that +5V link to the VIN to avoid return alimentation and current sniffing from the led strip.

At the moment, the project does not run on a battery, as it requires a buck-boost converter to maintain a fixed voltage of 5 V whilst running on battery power. This is not a priority at the moment, but if you wish, you can simply add one to the output of your power circuit controller.

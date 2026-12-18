# Home Assistant blueprints

Three automation blueprints for [Home Assistant](https://www.home-assistant.io/), born from
automations that run every day in a real home. Click a badge to import a blueprint into your
own Home Assistant, then create an automation from it and fill in the fields.

Requires Home Assistant **2024.10** or newer.

| Blueprint | What it does |
|---|---|
| [Overload warning - flash a light](#overload-warning---flash-a-light) | A light flashes while the house uses too much power, then goes back as it was |
| [Solar battery full - run the appliances now](#solar-battery-full---run-the-appliances-now) | Once a day, tells you the battery is full and the sun is free: start the washing machine |
| [Rain - close the shutters (ask first)](#rain---close-the-shutters-ask-first) | When it rains, asks on your phone (Close / Leave open) and closes anyway if nobody answers |

---

## Overload warning - flash a light

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fairox2001%2Fhome-assistant-blueprints%2Fmain%2Fblueprints%2Fautomation%2Fairox2001%2Foverload-flash-light.yaml)

When a power sensor stays above a threshold for a few seconds, the light you choose starts
flashing and keeps flashing as long as the power stays high. When the power drops, the light
goes back exactly as it was (on or off, brightness, colour), thanks to a scene snapshot.

Made for homes with a low contracted power, where the meter trips if the oven, the induction hob
and the kettle run together. In Italy typical contracts are 3, 4.5 or 6 kW and the meter allows
about 10% more (3.3, 4.95 or 6.6 kW): set the threshold a little below that.

| Input | Description | Default |
|---|---|---|
| Power sensor | Sensor with the power to watch, in W (whole house, a line, a socket) | – |
| Threshold | Flash when the power is above this value | 6000 W |
| Minimum duration | How long the power must stay above the threshold | 5 s |
| Light(s) to flash | One or more lights; they flash together and are restored | – |
| Blink interval | Seconds on and seconds off | 1 s |
| Maximum flashing time | Safety limit if the sensor gets stuck (0 = no limit) | 10 min |
| Notification (optional) | Any actions to run once when it starts; `{{ power }}` and `{{ threshold }}` are available | none |

**Example**: a 3 kW contract → threshold 3000 W, duration 5 s, the kitchen LED strip, and a
phone notification with the message `Power at {{ power }} W, switch something off!`.

---

## Solar battery full - run the appliances now

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fairox2001%2Fhome-assistant-blueprints%2Fmain%2Fblueprints%2Fautomation%2Fairox2001%2Fsolar-battery-full-alert.yaml)

When the home battery stays at or above a level (for example 100%) for a few minutes inside a
time window, you get one notification a day with the current solar production: it is the right
moment to start the washing machine, the dryer or the dishwasher, so the extra solar energy is
used instead of being wasted. It also checks at the start of the window, in case the battery was
already full earlier. No helpers needed: the "once a day" check compares the date this automation
last ran with today.

| Input | Description | Default |
|---|---|---|
| Battery level sensor | State of charge of the battery, in % | – |
| Solar power sensor | Current solar production (W or kW), shown in the message | – |
| Battery level | Notify when the battery is at or above this (use 98–99 if yours never shows 100) | 100 % |
| Minimum duration | How long it must stay at that level | 5 min |
| From / To | Time window for the notification | 08:00 / 17:00 |
| Notification actions | Any actions: mobile app, notify service, TTS... | – |

Variables you can use in the notification: `{{ message }}` (ready-made text),
`{{ battery_level }}`, `{{ solar_power }}`, `{{ solar_unit }}`.

**Example** notification action:

```yaml
action: notify.mobile_app_your_phone
data:
  title: Battery full
  message: "{{ message }}"
```

---

## Rain - close the shutters (ask first)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fairox2001%2Fhome-assistant-blueprints%2Fmain%2Fblueprints%2Fautomation%2Fairox2001%2Frain-close-shutters-confirm.yaml)

When it starts raining:

- **someone at home and inside the time window** → an actionable notification arrives on the
  phone (and watch) with two buttons, **Close** and **Leave open**. No answer → a reminder.
  Still no answer → the shutters close anyway;
- **outside the time window or nobody at home** → the shutters close at once;
- only the shutters that are **not already closed** (or closing) get the command; if they are
  all closed nothing happens and nobody is disturbed;
- **Leave open** turns on a pause helper: the automation stays quiet until the reset time or
  until everybody leaves. At the reset time (or when everybody leaves), if it is still raining,
  the shutters left open are closed;
- optional: a light flashes 3 times when the question is asked.

Before you start: install the Companion app on your phone and create a **Toggle** helper
(Settings → Devices & services → Helpers → Create helper → Toggle), for example "Rain pause".

| Input | Description | Default |
|---|---|---|
| Rain sensor | Binary sensor (on = raining) or numeric sensor (e.g. rain rate) | – |
| Rain threshold | For numeric sensors: raining when above this | 0 |
| Shutters / covers | The covers to close | – |
| People or zone | Persons, device trackers and/or a zone used to know if someone is home | – |
| Ask from / Ask until | Time window in which the automation asks first | 07:00 / 22:00 |
| Phone | Companion app device that gets the question | – |
| Time to answer | Wait before the reminder | 2 min |
| Time to answer the reminder | Wait before closing anyway | 1 min |
| Tell me when they close without asking | Simple notification on automatic closing | on |
| Pause helper | The Toggle (input_boolean) used by "Leave open" | – |
| Reset time | When the pause ends (and the shutters close if it still rains) | 23:00 |
| Light(s) to flash | Optional visual alert at home | none |
| Texts | Title, question, buttons and messages, translate them if you like | English |

**Example**: a weather-station rain-rate sensor with threshold 0, the living-room and kitchen
shutters, the two persons of the house, window 07:00–22:00, your phone, the Toggle helper
"Rain pause" and reset at 23:00.

---

## Italiano

Tre blueprint di automazione per Home Assistant, nate da automazioni che uso ogni giorno a casa.
Clicca il bottone "Import" di ogni blueprint per importarla nel tuo Home Assistant, poi crea
un'automazione da quella blueprint e compila i campi.

- **Overload warning - flash a light**: quando il consumo supera la soglia per qualche secondo,
  una luce lampeggia finché il consumo resta alto, poi torna com'era. Utile con i contatori da
  3, 4,5 o 6 kW, per spegnere qualcosa prima che scatti il contatore.
- **Solar battery full - run the appliances now**: quando la batteria dell'impianto
  fotovoltaico è piena, una volta al giorno ti avvisa con la produzione del momento: è l'ora di
  accendere lavatrice, asciugatrice o lavastoviglie.
- **Rain - close the shutters (ask first)**: quando piove chiude le tapparelle; se c'è qualcuno
  in casa, prima lo chiede sul telefono (Chiudi / Lascia aperte) e se nessuno risponde chiude
  lo stesso. "Lascia aperte" sospende tutto fino all'ora di reset. I testi della notifica si
  possono tradurre in italiano nella sezione "Texts".

Serve Home Assistant 2024.10 o più recente.

## License

[MIT](LICENSE)

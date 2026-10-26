# Web Interface

Once the device is on WiFi it can be reached at **http://mokabot.local** (mDNS) or at its IP address. On routers that register DHCP hostnames, **http://mokabot** also works.

## Pages

| URL | Page |
|---|---|
| `/` | **Brew chart** (Chart.js): temperature, estimated pressure and target. Line colours can be changed. The brew is recorded on the device, so the whole curve shows even if you open the page late |
| `/settings` | **Settings**: see [[Settings Reference]]. Also used for saved brews and firmware upload |
| `/debug` | Live debug view |

## JSON API

Handy for scripts, logging or home automation.

| Method | Endpoint | Returns / does |
|---|---|---|
| GET | `/temperature` | `{"temp":°C,"pressure":bar}` |
| GET | `/brewInfo` | `{"temp","pressure","time":brew seconds,"status":0-3}` |
| GET | `/brewHistory?session=S&from=N` | `{"session","mode","active","next","samples":[[s,tempC,pressureBar,targetC],…]}`. Pass the `session` and `next` you got back to fetch only new samples |
| GET | `/brewSlots` | `{"A":{"samples","seconds","mode"}|null,"B":…,"C":…}` |
| POST | `/brewSave` (`slot=A|B|C`) | Saves the last brew. Only while the moka is OFF |
| POST | `/brewDelete` (`slot=A|B|C`) | Deletes a saved brew |
| GET | `/settingsInfo` | Current settings as JSON |
| GET | `/set?Name=value&…` | Changes settings (see [[Settings Reference]]) |
| POST | `/firmware` | Uploads a `.bin` and reboots into it |

Status codes: `0` OFF, `1` preheat, `2` extraction (bloom + brew), `3` manual power. In manual power, pressure and target are `null` in the history.

> [!WARNING]
> The web interface has **no authentication**. Anyone on your network can change settings or flash firmware. Keep MokaBot on a trusted network.

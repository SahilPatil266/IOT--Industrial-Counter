# Quantifire: IoT Industrial Counter

A prototype that counts cloth pieces automatically at textile workstations and shows the counts to a manager in a web
dashboard.

In garment factories such as those in Tirupur, India, pieces are often counted by hand, which is slow and leads to
mistakes and disputes. Quantifire puts a low-cost infrared (IR) sensor at each station: a worker swipes a finished
piece past it and the count goes up by one.

It was a three-person IoT course project by Rahul, Sahil and Ruben. The project slides are in [`IOT.pdf`](IOT.pdf).

**This repository contains the web dashboard only.** The microcontroller code and the backend are not included.

## How it fits together

```text
IR sensor -> NodeMCU ESP8266 -> backend + database -> React dashboard
        not in this repository                        this repository
```

| Part | Technology | In this repository |
|---|---|---|
| Station counter | NodeMCU ESP8266 with an IR sensor | No |
| Backend | API on port 5000, with MongoDB according to the slides | No |
| Manager dashboard | React 18, React Router, React Bootstrap, axios | Yes |

The slides put the parts at about 250 rupees for a NodeMCU and 30 rupees for an IR sensor.

## Run the dashboard

You need Node.js.

```bash
git clone https://github.com/SahilPatil266/IOT--Industrial-Counter.git
cd IOT--Industrial-Counter
npm install
npm install bootstrap@5
npm start
```

The `bootstrap` step is needed because the code imports it but `package.json` does not list it. Then open
http://localhost:3000.

The build was checked on Node 22. It was not tested with a sensor or backend.

## Connect a backend

The Stations page requests `http://127.0.0.1:5000/api/sensor-data` and expects JSON like this:

```json
{ "sensor/count": 42 }
```

The address is set in `src/Stations.js`. The backend must allow cross-origin requests from the dashboard. Without a
backend, the page still loads but Station 1 has no number.

## Pages

| Path | Shows |
|---|---|
| `/` | Welcome page |
| `/stations` | Counts for four stations |
| `/about`, `/contact` | Placeholder text |

## Limitations

- Only Station 1 reads live data. Stations 2 to 4 show fixed example numbers.
- The count loads once when the page opens. Refresh to see a new value.
- There is no login. The "Signed in as" name is fixed text, and "Add Node" does nothing yet.
- `npm test` fails: it still holds the default Create React App test, and Jest cannot load the installed axios version.
- Counting accuracy was not measured in the material here.

## Ideas for later

The slides suggest adding a DHT11 temperature sensor to warn about overheating machines. Live updates and real data for
every station would come first.

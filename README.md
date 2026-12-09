# Weather for CrossPoint

Show current, local weather conditions and a three-day forecast on CrossPoint's sleep screen.

New in v0.2.0: Vertical layout!

![Weather for CrossPoint running on an Xteink X4](./cover.jpg)

## Installation

Install the plugin from [Plugin Hub](https://github.com/crosspoint-reader/crosspoint-plugin-hub), or manually
copy the files listed in
[`weather.crosspoint-plugin/manifest.json`](weather.crosspoint-plugin/manifest.json)
into `/plugins/weather/` on the reader's SD card.

## Set up

In the CrossPoint web interface, open the Weather settings, search for a city,
select it, and save. Choose the display layout, time format, and temperature
unit, then put the reader to sleep to download the updated sleep image.

**Note:** Make sure the reader is set up to show a sleep image and that any existing sleep image is backed up.

## Examples

Horizontal layout

![Horizontal layout](./example-horizontal.png)

Vertical layout

![Vertical layout](./example-vertical.png)

## Worker (optional)

The plugin uses a hosted Worker by default. It requests forecasts from
Open-Meteo and generates the sleep-screen BMP based on a template svg file.

To run your own Worker, from the repository root:

```sh
cd worker
npm ci
npm run dev
```

Deploy it to your Cloudflare account in a separate terminal:

```sh
cd worker
npx wrangler login
npm run deploy
```

After deployment, change `worker_url` in the plugin's `config.json` on the SD
card to your Worker endpoint ending in `/weather.bmp`. Keep the full path; the
plugin appends the location and display settings to it.

## Privacy

The plugin's backend does not record your location or add it to logs, and it does not keep records of requests.
Cloudflare may temporarily cache the generated image for up to one hour.
Open-Meteo may include search text or coordinates in its troubleshooting logs for up to
90 days; see its [privacy terms](https://open-meteo.com/en/terms).

## Attribution

Weather data is provided by [Open-Meteo](https://open-meteo.com/) and its
weather-model providers under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
The bundled Inter font is under the SIL Open Font License (see
[`worker/src/Inter-LICENSE.txt`](worker/src/Inter-LICENSE.txt)); Lucide icons
are under the ISC license.

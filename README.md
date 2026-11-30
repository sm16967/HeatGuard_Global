# HeatGuard_Global
HeatGuard Global helps outdoor workers understand hot-weather conditions and stay safer. It combines live forecast data with your job details, a measured-heat (WBGT) logging page, shift tracking, safety alerts and one-tap emergency first aid. It runs in any browser, needs no account, and keeps your data on your own device.

Know the heat before your shift starts.

HeatGuard Global is a free web app that helps people who work outdoors understand hot weather and stay safer. It shows live weather, gives reminders that fit your job, lets you record real heat measurements (WBGT), tracks your shifts, and puts emergency first-aid steps one tap away.

It is one single HTML file. No account, no server, no installation, no build tools.

Safety notice: HeatGuard gives general heat-safety information only. It is not a medical device and not a certified workplace heat assessment. It never tells you that you are "safe". Always follow your workplace safety rules, watch for symptoms, and call your local emergency service if someone may have heat stroke.

Contents

What it does
Quick start
How to use it
The weather URLs
What is WBGT?
Your data and privacy
Put it on the internet
Troubleshooting
Limits you should know
Credits and license
What it does

Feature

What it means for you

Live weather

Temperature, "feels like", humidity, wind, UV index, rain chance, sunrise and sunset for any city. Updates every 15 minutes while the app is open.

Shift planner

Choose when you start and how long you work to see the forecast for your hours.

24-hour heat strip and 3-day outlook

See which hours are cooler or hotter, and what the next 3 days look like.

Work profile and reminders

Tell the app your job, workload, clothing and heat experience. You get reminders that fit your work, and each one explains why you see it.

Worksite check

Enter a measured WBGT reading, compare it with your workplace limit, and use a 10-point worksite checklist.

Safety alerts

Alerts for your chosen "feels like" level, very high UV, thunderstorms, and a measured WBGT at or above your limit.

⏱ Shift tracker and history

Start and end shifts, log cooling breaks, add notes, and export your records as JSON or CSV.

Emergency button

A red button on every screen shows what to do for suspected heat stroke, with a call button. Emergency numbers for 35 countries are included.

Safety guide

First aid for heat cramps, heat exhaustion and heat stroke.

Help center and tour

An animated welcome and guided tour for new users, plus a ? help window that explains every feature.

Works everywhere

Phone, tablet, laptop and wide screens. Light and dark themes. °C/°F and km/h/mph.



How to use it

Choose your location. Tap a quick city (Dhaka, London, New York, Tokyo, Sydney), search for any city, or press Use my location. The browser asks for permission only when you press that button.
Read the top weather card. "Feels like" is a weather-model estimate. It is not WBGT.
Set up your Profile. Answer six questions about your work. No medical details are asked.
Turn on alerts. Tap the bell. Choose your own alert levels in Settings.
Plan your shift. Pick a start time and length in the Plan your shift card.
Record real heat on the Worksite page. Enter a WBGT meter reading, add the limit from your workplace heat plan, and tick the checklist.
Track your shift. Open Shift, press Start shift, log cooling breaks, then End shift. Past shifts are in History.
Know the emergency steps. Use the red ** Emergency** button on any screen. Read the Safety page before you need it.
Need help? Tap the ? button at any time. To see the tour again, go to Settings → Restart tutorial.

The weather URLs

HeatGuard gets weather from Open-Meteo. It needs no API key and no sign-up, only two web addresses. They are already set up in the file.

What is WBGT?

WBGT stands for Wet Bulb Globe Temperature. It is the heat reading used for work safety. It combines four things: air temperature, humidity, radiant heat (sun and hot surfaces) and air movement.

A WBGT meter measures it at your work area. A phone weather app cannot.
HeatGuard shows your own reading as MEASURED and the weather-model "feels like" as ESTIMATED, so you never confuse the two.
HeatGuard does not choose a safe limit for you. The right limit depends on workload, clothing and how used to the heat workers are. Get it from your employer, a safety professional, or official guidance (NIOSH, OSHA).
A reading below your limit does not guarantee safety.
The ? help window has a full WBGT tab that explains how to measure it step by step.

Your data and privacy

No account, no ads, no analytics.
Your profile, shifts, notes, readings and settings are stored only in your own browser (local storage). They never leave your device.
The only information sent out is the coordinates of the place you chose, sent to Open-Meteo to get the forecast.
Clearing browser data, using private mode, or pressing Settings → Delete all data removes your records. Use History → Export to keep a backup.
Put it on the internet

Because it is a single static file, you can host it for free:

Rename heatguard-global.html to index.html.
Upload it to GitHub Pages, Netlify, Cloudflare Pages or any static host.
Open the link it gives you. Use https.
Open-Meteo's free plan is for non-commercial use, and the app shows the credit it requires ("Weather data by Open-Meteo.com"). For a commercial product, check Open-Meteo's terms and plans first.

Troubleshooting

Problem

What to try

"Could not reach the weather service"

Check your internet connection and press Retry. Check that the two URLs in the file are correct.

Weather is marked "out of date"

You are offline, an update failed, or the data is over 1 hour old. Press Refresh when you are online.

City search finds nothing

Check the spelling, or try a larger nearby city.

The tour does not appear

The app remembers it if you finished or skipped it. Use Settings → Restart tutorial.

No notification when the app is closed

Notifications only work while HeatGuard is open in your browser. A closed app needs a push server, which this version does not have.

Browser notifications are blocked

Allow notifications for the site in your browser settings. Meanwhile, alerts still show inside the app.

My records disappeared

Browser data was cleared, or you used private mode. Export backups regularly.

Limits you should know

Weather is a model estimate for an area, not the exact conditions at your worksite.
"Feels like" is not WBGT.
The app has no medical risk score and no universal safe/unsafe threshold. Alert levels are your own settings, not medical limits.
The Shift planner and heat strip are for planning conversations. They are not rest-schedule recommendations.
This single-file version cannot be installed as a phone app and does not cache the app itself for offline use. Offline, it shows the last saved weather, clearly marked as possibly out of date.
Tested with automated browser tests in Chromium using simulated weather. Not yet tested on real phones, Safari or Firefox, or with live weather at scale.
The emergency numbers and safety wording were written without professional review. Have an occupational-health or first-aid professional check them, and confirm numbers locally, before real workplace use.
Credits and license

Weather and city search by Open-Meteo.com.
Built with plain HTML, CSS and JavaScript. No frameworks and no AI model. The reminders use simple, readable rules.
License: this project does not currently include a license. Under copyright law, that means all rights are reserved by the author: other people may view the file, but they are not given permission to copy, change or share it. If you want others to reuse it, add a LICENSE file (for example MIT, which is short and permissive) and update this section. Open-Meteo's terms for weather data are separate from the license of this app.
Stay cool.

Drink water. Find shade. Look out for each other.

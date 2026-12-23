---
layout: privacy
title: Can Do privacy policy
permalink: /privacy/
---

# Can Do privacy policy

Last updated: 12 December 2026

Can Do is an application (app) for planning routes and recording runs. You can use
the app without an account.

Can Do is operated by Lachy Wharton.

Privacy contact: [candoappsupport@gmail.com](mailto:candoappsupport@gmail.com).

## Your runs and routes

Can Do stores recorded GPS points, step readings, air pressure readings,
run times and run history on your phone. It also stores your planned
routes and preferences there, and your weight and calorie estimates if
you use active calories. Can Do keeps your recorded runs, weight and
calorie estimates out of phone backups. Can Do has no account service or cloud run sync.

Some information about your runs leaves your phone: the app sends run totals (such as the total distance moved) to our analytics service, and map services receive information about places
you view or plan routes through, as explained below.

## Location and motion permissions

With your permission, Can Do uses location to centre the map and record a
run. Location recording continues during a run, including pauses, with the
app in the background or the phone locked.

Motion & Fitness on iPhone, or Physical activity on Android, lets Can Do
count your steps during a run. Can Do also uses your phone's air pressure
sensor, if it has one, to measure climb. These readings stay on your phone
with your run.

You can change these permissions in your phone's Settings. Some features
will not work without them. These permissions are separate from analytics
collection.

## Maps and elevation

Can Do uses Mapbox to display maps, find paths and estimate elevation changes for routes. Mapbox receives requested map areas and coordinates used in route requests. Making map pictures for run history also requests map data for those areas. The run trace is drawn over the pictures on your phone.

Mapbox receives connection information, including your IP address, and may receive SDK identifiers and app or device information for service operation, billing and security. Can Do disables Mapbox's optional location telemetry. This does not stop requests needed to provide maps and routes.

For planned elevation, Can Do downloads parts of public Copernicus terrain files hosted on Amazon Web Services (AWS). AWS receives your IP address and requests for the relevant terrain area. Your recorded run is not uploaded to AWS.

See [Mapbox's privacy policy](https://www.mapbox.com/legal/privacy) and [AWS's privacy notice](https://aws.amazon.com/privacy/).

## Apple Health and Health Connect

If you allow it, Can Do adds a copy of each saved run to Apple Health on
iPhone or Health Connect on Android. The copy has the run's times and
distance, and its route (precise locations and times) if you allow routes.
On iPhone it can also include your climb. Can Do does not add your weight
or calories. If you choose, Can Do reads your latest body weight (see
Weight and active calories). It reads no other health data.

Can Do adds the copy on your phone. It does not send it to our servers or
our analytics service. Our analytics service learns only which access you
allowed, whether each copy was added successfully and the grouped weight
information listed in Weight and active calories.

You can turn off this access in Apple Health or Health Connect at any
time. Deleting a run in Can Do does not delete the copy: delete it in
Apple Health or Health Connect.

## Weight and active calories

Active calories are optional. If you use them, you type your weight, or
Can Do reads your latest body weight from Apple Health or Health Connect.
Can Do stores your weight, its source and its date on your phone. Each
run also keeps the weight used and its calorie estimate.

Your weight, calorie estimates and the date of a health weight stay on
your phone. Can Do does not send them to our servers, our analytics
service, crash reports or other third parties. They are not on share
cards, in run files you export or in the copy of a run added to Apple
Health or Health Connect. Session replay masks them.

Our analytics service receives only grouped information: whether you set a
weight, whether calories show, the weight source and unit, whether you
changed a run's weight up or down, and roughly by how much, and how old a
health weight was. On Android, it also learns whether you allowed weight
access. For each estimate, it receives measures that do not use your weight and cannot be
used to reverse-engineer your weight, such as calories per kilogram per
kilometre.

You can hide calories at any time; saved data stays. You can change or
clear the weight for one run. If you clear your weight in Settings, new
runs get no estimate. Past runs keep theirs unless you also choose to
delete them. Deleting a run deletes its weight and estimate. You can turn
off weight access in Apple Health or Health Connect.

## If you connect Garmin Connect

Connecting Garmin Connect is optional. This section applies only if you
connect it.

**What we receive.** After you connect, Garmin sends us each running
activity that you record on your Garmin device and sync with Garmin
Connect. An activity includes its start time, distance, durations,
elevation, heart rate, cadence, speed, calories, steps, the activity name,
the device model and, where available, the route you ran, which is
precise location. We do not receive activities that you recorded before
you connected.

**How we handle it.** We hold each activity only until Can Do on your
phone collects it, then we delete it from our systems. If Can Do does not
collect an activity within 30 days, we delete it. While you are connected,
we keep the connection details that Garmin gives us and the IDs of
activities already delivered, so that each activity comes to Can Do only
once. After Can Do collects an activity, it is stored on your phone with
your other runs. Heart rate is health information. We use it only to show
it to you in Can Do.

**How we use it.** We use Garmin data to show your runs in Can Do and, as
with your other runs, to understand app use and fix problems. We do not
sell it or use it for advertising. Run totals and screens from Garmin runs
are included in analytics and session replay in the same way as runs you
record in Can Do (see Analytics and crash reports). Garmin routes, heart
rate and the other measures listed above are not sent to analytics. We do
not use Garmin data to train, test or improve artificial intelligence. Can
Do only reads your activities. It does not change anything in Garmin
Connect.

**Disconnecting and deletion.** You can disconnect in Settings › Garmin
Connect, or remove Can Do's access in your Garmin Connect account. When
you do, we stop receiving your activities and delete the activities we
hold for you and your connection details. Runs already on your phone stay
there until you delete them. You can delete them one at a time, or all
together when you disconnect. Deleting a run in Can Do does not delete it
from Garmin Connect. If you no longer have your phone, remove Can Do's
access in Garmin Connect, and we delete what we hold for you.

## Analytics and crash reports

We use PostHog to understand app use and find problems. It receives:

- A random install ID, event times and app, device, operating system and build information. The ID is randomly assigned and groups activity from the same installation.
- Interactions such as opening screens, planning routes, changing settings and starting, saving or discarding runs.
- Fitness totals, including run distance, duration, elevation and pace measurements, plus run counts and weekly totals. Discarding a run does not prevent its totals from being sent as analytics.
- If you use active calories, grouped weight and estimate information, never your weight or calories (see Weight and active calories).
- Performance and diagnostic information, such as response times, battery levels and errors.
- Crash reports, when "Help improve Can Do" is on (see Session replay and crash reports).

**Can Do excludes recorded GPS traces and route coordinates from the product analytics it sends to PostHog.**

Can Do stores the install ID in secure storage on your phone. On iPhone,
it can stay after you delete and reinstall the app. Uninstalling does not
delete data already sent to PostHog.

Can Do is configured to remove coordinate and access-token text from
JavaScript analytics and error events. Native crash reports follow a
separate path and can contain technical system information. We do not send
recorded GPS traces or raw step and barometer readings to PostHog. PostHog
receives an IP address to handle the connection; our project is configured to
keep client IP addresses out of stored events and not derive a location from them.

## Session replay and crash reports

Session replay and crash reports are on unless you turn them off. You can turn
them off with "Help improve Can Do" on the first screen of the app. When replay
is on, PostHog records app interactions, which lets us review how you use the app
and how the app behaved. The main map, run map pictures, text inputs, weight and
calories are masked in replays. Other visible information can be recorded, including run dates,
distances, times, paces, elevation charts and summaries. Replay does not record
microphone audio or the camera. Network request and console log recording are
disabled.

## How we use and share information

We use this information to operate Can Do, understand which features help
runners and fix reliability and performance problems. We do not sell your
data, show advertisements or use your data for advertising across other
companies' apps or websites.

PostHog processes our project data in its EU hosting region in Frankfurt,
Germany. Mapbox processes data in the United States and other countries.
AWS serves terrain downloads. Their service providers may also process
information outside Australia. Garmin activities are received and held by
our hosting provider, Cloudflare, until Can Do collects them. Cloudflare
may process them outside Australia. Expo, which delivers app updates to
beta testers, may process update requests in the United States and other
countries. See [PostHog's privacy information](https://posthog.com/docs/privacy).

### TestFlight users

Apple collects TestFlight crash logs and usage information and shares them
with us. Feedback you submit is also shared with us and may include your
name, email and screenshots. We use it to improve Can Do. See
[TestFlight and privacy](https://www.apple.com/legal/privacy/data/en/test-flight/).

TestFlight versions of Can Do use Expo to get app updates. When the app
opens, it asks Expo for an update. Expo receives your IP address, your
phone's operating system, the app version and update channel, and a random
token that counts how many phones received an update. Expo does not receive
your runs, routes, location, health data or Garmin data. See
[Expo's privacy policy](https://expo.dev/privacy).

### Exporting and sharing

If you export and share a route or run file, it can contain precise locations.
The recipient or service you choose to send it to receives it. If you send it to us for
support, we receive its contents. **Share it only with people you trust.**

## Retention, access and deletion

Recorded runs remain on your phone while you keep the app and its data.
Deleting the app removes local app data, but does not necessarily remove
the install ID on iPhone, exported files or data held by service providers.
Cached map pictures expire after 30 days and can be made again.

Analytics events and related information may remain in PostHog for a year or
longer. Session recordings are normally kept for one month. Deleting Can Do
does not automatically delete information already sent to PostHog.

Mapbox normally retains IP addresses for 30 days, with exceptions for
investigations; other retention periods depend on purpose.
AWS request handling is governed by its privacy notice.
Expo keeps update request information for as long as it needs it to
deliver and count updates, under its privacy policy.
Garmin activities that we delete can remain in Cloudflare's recovery copy
for up to 30 days.

Contact us to request access, correction or deletion of information we hold,
or to raise a complaint. We may need enough information to find the right
installation, because the app does not collect your name or email at sign-up.
Do not send a full run export just to identify yourself. We can request
deletion of the matching PostHog profile, events and recordings. Data held
independently by other providers is subject to their request procedures.
Copies you shared with others are outside Can Do's control.

## Changes

We will update this policy when the app's data practices change. The
published policy will show the date of its latest update.

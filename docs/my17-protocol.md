# MY17 (SiriusXM) vehicle protocol notes

Recovered from the decompiled HondaLink Android app 5.5.6 (`com.honda.hondalink.connect`) and
confirmed against a live 2019 Insight (December 2026) for the dashboard read.

The vehicle record (`GET /REST/NGT/MyVehicle/1.0`) of these vehicles has `TelematicsPlatform`
`MY17` (`AppConstants.TELEMATICS_PLATFORM_MY17`). The app's feature matrix gives them the
target method `SXM` (`jk.g.g0(vin)`; other values are `CIG`, `OnstarCIG` and `FCEV`).

## Dashboard

For `SXM` vehicles the app sends an empty `CIGDashBoardPostRequest` (`oj/c.C2`), which Gson
writes as `{}`:

```
POST https://wsc.hondaweb.com/REST/NGT/CIG/dbd/latest/{VIN}
Authorization: Bearer <HIDAS access token>
bearerToken: <HIDAS access token>
hondaHeaderType.*: as for other CIG calls

{}
```

The CIG body (`{"fromDate": "", "toDate": ""}`) and the `evInfoRequest` body the app sends
Clarity vehicles are both rejected with HTTP 400 `0001-01-1151`. The app does not send the CIG live refresh
(`/REST/NGT/CIG/dbd/async`) for these vehicles; the car uploads data on its own.

Reply observed on a 2019 Insight (`responseBody`):

| field | example |
|---|---|
| `timestamp` | `2026-12-17T06:30:31+00:00` |
| `odometer` | `{"value": "38760", "unit": "mile", "eventDate": ..., "isUploaded": "1"}` |
| `fuelLevel.currentLevel` | `{"value": "23", "unit": "%", ...}` |
| `fuelLevel.driveRange` | `{"value": "58", "unit": "mile", ...}` |
| `oilLife` | `{"value": "80", "unit": "%", ...}` |
| `warningLamps` | `eventDate`, `firstReceptionDate`, `lastReceptionDate` (no lamps on) |
| `maintenanceMinder` | `{"mmCodes": "", ...}` |

No door, window, tire, GPS or engine status.

## Remote commands

`mb0/e.T0` handles `SXM` vehicles. Engine start, engine stop, lock and unlock go through
the same CIG endpoints as MY21 vehicles (`hj/b.I0` -> `jj/a.w6`):

```
POST /REST/NGT/CIG/eng/async/srt   {"device": VIN, "pin": PIN, "extend": false}
POST /REST/NGT/CIG/eng/async/sop   {"device": VIN, "pin": PIN}
GET  /REST/NGT/CIG/eng/results/{cigServiceRequestId}
```

Lock (`/REST/NGT/CIG/lk/async/alk`) is sent without the `delay` field (`mb0/e.E`). The app
polls results every 2-5 seconds (`mb0/b.j`, `AppConstants.l`). Only Find My Car differs: it
posts to `/REST/NGT/vehiclelocaterAsync/1.0` (`jj/a.w5`), which this integration does not
implement.

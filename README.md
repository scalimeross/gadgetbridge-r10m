# Gadgetbridge for the R10M smart ring (Yucheng YCBT)

An unofficial [Gadgetbridge](https://codeberg.org/Freeyourgadget/Gadgetbridge) build that makes the cheap **R10M smart ring** (vendor app *Smart Health*, `com.yucheng.smarthealthpro`) usable without the vendor app – including **blood pressure and SpO2 in Samsung Health** via Health Connect.

It is based on the open Gadgetbridge pull request [#6239](https://codeberg.org/Freeyourgadget/Gadgetbridge/pulls/6239) ("R20 / R11M smart ring support, Yucheng YCBT family") by arielsaghiv, with extra changes for the R10M.

> **Deutsch – Kurzfassung:** Inoffizielle Gadgetbridge-Version für den Smart Ring R10M (App „Smart Health“). Puls, Blutdruck und SpO2 werden gemessen (manuell oder automatisch nach Zeitplan), gespeichert und über Health Connect an Samsung Health weitergegeben. Dazu Schritte, Schlafphasen mit Schlafbeurteilung und Blutdruck-Kalibrierung wie in Smart Health. APK unter *Releases*. Die App-Texte gibt es auf Deutsch, Englisch, Französisch und Italienisch.

## What works

Tested on one ring ("R10M xxxx") with a Samsung Galaxy phone (Android, Health Connect built in):

- Pairing (the device-name filter now also accepts `R10M` / `R11M`)
- Manual measurements of heart rate, blood pressure and SpO2 (buttons on the device card and "measure now" in the charts); tapping again restarts a measurement
- **Blood pressure calibration** like in Smart Health (Device → Settings → Health → *Blood pressure calibration*): enter a cuff reference value, it is sent to the ring (`AppBloodCalibration` 0x0303)
- **Automatic measurements on a schedule** (Device → Settings → Health → *Measure automatically*): every 10/15/30/60/120/240 min, aligned to the clock, optional time window (e.g. 06:00–22:00), each value can be switched off. The first run after 06:00 and after 10:00 also fetches the ring's history, so last night shows up without a manual refresh
- Dashboard tiles for heart rate and SpO2, time of the last measurement on the HR/BP/SpO2 tiles
- Measurement log (list of single readings with rating) under the HR, BP and SpO2 charts
- Steps / distance / calories from the ring's own 30-minute history
- Sleep phases from the ring in dashboard and sleep chart (complete nights, see below)
- **Sleep assessment** under the daily sleep chart: total, deep, REM, light, awake time and wake-ups, rated against adult reference ranges and compared with your average of the previous 7 nights, plus a score 0–100
- Correct battery level (from device info)
- **Health Connect export**: heart rate, SpO2 and **blood pressure** (the `WRITE_BLOOD_PRESSURE` permission was missing in the manifest), automatic export after every measurement
- Selectable main colour, own texts in EN / DE / FR / IT

## Good to know about the R10M

- The R10M does **not** measure heart rate, blood pressure or SpO2 on its own. The vendor app triggers every measurement. This build therefore runs its own schedule. Measurements only happen while the ring is connected to the phone.
- Steps and sleep **are** stored by the ring and are read from its history.
- The ring streams only the history type that was requested **last**; every new request aborts the running transfer. This build requests steps, sleep, all-metrics, HR, BP and workouts one after the other.
- Sleep is sent in 176-byte frames that cut through sessions; sessions (`AF FA` + length) are reassembled before parsing. ACKing sleep frames makes the R10M resend the whole transfer endlessly, so they are not ACKed.
- Blood pressure and SpO2 measurements send no intermediate values (result after ~25–60 s); the ring's start reply (`03 2F` → `00`) is taken as "running".
- Samsung Health takes blood pressure and SpO2 from Health Connect. If a Galaxy Watch is registered as heart-rate source, Samsung Health keeps showing the watch's heart rate.
- If Samsung Health does not pick up new data: in Health Connect remove Samsung Health's permissions (keep the data), force-stop Samsung Health, grant the permissions again.

## Install

1. Download `Gadgetbridge-R10M-v28.apk` from **Releases** and install it (allow installation from unknown sources).
2. It installs as a separate app **"Gadgetbridge (Nightly)"** next to an official Gadgetbridge. Only one app should be connected to the ring at a time – close/disconnect *Smart Health* first.
3. Add the ring in Gadgetbridge, then set up *Measure automatically* and, if wanted, Settings → External integrations → Health Connect.

## Build it yourself

```
git clone https://codeberg.org/arielsaghiv/Gadgetbridge.git -b feature/r20-ycbt
cd Gadgetbridge
git apply /path/to/patches/r10m-on-top-of-pr6239.patch
./gradlew assembleMainlineNightly
```

Requirements: JDK 21, Android SDK platform 36 / build-tools 36.0.0. The version code is taken from the number of git commits, so build inside a git repository. On machines with 8 GB RAM, `org.gradle.jvmargs=-Xmx3g` and `org.gradle.workers.max=1` in `gradle.properties` help.

The full source code of the released APK is attached to each release as a ZIP (required by the AGPL).

## Changes compared to PR #6239

`patches/r10m-on-top-of-pr6239.patch` contains all changes (42 files). The main ones:

| Area | Files |
|---|---|
| Device recognition (`R10M`/`R11M`), measure buttons, step/sleep provider | `devices/r20/R20Coordinator.java`, `R20MeasureCardAction.java`, `R10StepsActivitySampleProvider.java` |
| Measurement scheduling and supervision, sequential history sync, sleep reassembly, battery, new-data signal for Health Connect | `service/devices/r20/R20DeviceSupport.java`, `R20Packet.java`, `res/xml/devicesettings_r20_auto_measure.xml` |
| Blood pressure calibration | `R20SettingsCustomizer.java`, `res/xml/devicesettings_r20_bp_calibration.xml` |
| Sleep assessment | `activities/charts/R10SleepAssessment.java`, `SleepDailyFragment.java` |
| Health Connect | `AndroidManifest.xml` (blood pressure permission), `healthconnect/syncers/HeartRateSync.kt` |
| Dashboard / charts | `DashboardHeartRateWidget.java`, `DashboardSpo2Widget.java`, `R10MeasurementLog.java`, chart fragments, `ActivityChartsActivity.java` |
| Theme colour (optional, cosmetic) | `ThemeColorUtil.java`, `r10_theme_colors.xml`, `AbstractGBActivity.java`, … |
| Translations | `res/values*/r10_strings.xml` |

## Disclaimer

Unofficial build, not affiliated with the Gadgetbridge project or the ring manufacturer. The ring's readings (especially blood pressure) are estimates and not medically validated. Use at your own risk.

## License

GNU Affero General Public License v3.0, like Gadgetbridge. All credit for Gadgetbridge goes to its contributors, and for the YCBT driver to the author of PR #6239.

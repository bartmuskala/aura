# Aura: private health tracking for iPhone

*Your health, understood. Privately.* · **[gdorgian.github.io/aura](https://gdorgian.github.io/aura/)**

Aura is a free health app for iPhone that helps you sleep better, recover smarter, train with purpose and see how you're aging, one day at a time. It tracks sleep, recovery, HRV, strain and body age from your wearable, smart scale and Apple Health.

Everything is worked out on your phone and stays there. No account, no subscription, no cloud.

<p align="center">
  <img src="images/1.jpg" width="32%" alt="Today, with Svea's note on top">
  <img src="images/2.jpg" width="32%" alt="The new Svea">
  <img src="images/3.jpg" width="32%" alt="Your body age in 20 years">
</p>
<p align="center">
  <img src="images/4.jpg" width="32%" alt="Your blood test, read as one">
  <img src="images/5.jpg" width="32%" alt="Over 4,000 exercises">
  <img src="images/6.jpg" width="32%" alt="Fitbit Air, early">
</p>
<p align="center">
  <img src="images/7.jpg" width="32%" alt="Your supplements on a shelf">
  <img src="images/8.jpg" width="32%" alt="A smart alarm">
  <img src="images/9.jpg" width="32%" alt="Your rings, your style">
</p>

- **Today:** your orb, your night and your day, with your supplements and your next alarm.
- **Sleep and recovery:** how well you rested, and what it means for today.
- **Your body age:** what adds years, what takes them off, and where you'll be in 20 years.
- **Training:** sessions, routines and routes, over 4,000 exercises with videos, and Strava and Hevy built in.
- **Labs:** a whole blood test from photos or a PDF, with out-of-range results first.
- **Log anything:** type it the way you'd say it. Aura sorts it out on your phone.
- **Svea:** an optional AI companion that reads your own data. Like texting a friend.

Every feature, with pictures: **[gdorgian.github.io/aura](https://gdorgian.github.io/aura/#everything)**

Aura reads heart-rate straps, Fitbit Air (early) and smart scales, and brings in your history from other apps and devices. Every release goes further.

## FAQ

**Does it work with WHOOP? Do I need a WHOOP membership?**
Aura reads WHOOP 4.0, 5.0 and MG straps directly over Bluetooth, with no WHOOP membership or subscription. It never logs in to a WHOOP account or a WHOOP server.

**Which devices work?**
WHOOP 4.0, 5.0 and MG straps, Fitbit Air (early), 38 Bluetooth smart scales, and Apple Health. Aura also brings in your history from Strava, Hevy and other apps.

**What does it track?**
Sleep stages and sleep score, recovery, HRV, resting heart rate, strain, workouts, SpO₂, skin temperature, body age, weight, bloodwork, food and water.

**Is it free? Is it on the App Store?**
Free, with no ads and no account. It isn't on the App Store: you install the IPA with SideStore, AltStore or Sideloadly.

**Does my data leave my phone?**
Your health data is worked out and kept on your iPhone. Apple Health, Strava, Hevy and the optional Svea AI get data only if you turn them on.

**[Download Aura](https://github.com/gdorgian/aura/releases/latest)**: install the IPA with your usual sideloading tool. Updates arrive inside the app from then on.

## Android (this fork)

`android/` holds an Android build of Aura: the Kotlin / Jetpack Compose app from [NOOP](https://github.com/bartmuskala/noop) (`android/`), rebranded as Aura (name, icon, app id `io.github.bartmuskala.aura`). It reads WHOOP 4.0 and 5.0/MG straps over Bluetooth and keeps everything on the phone. It is not a port of the iOS Aura features (Svea, Labs, body age, the exercise library and so on): the iOS source isn't published.

- **Download:** every push that touches `android/` runs the *Android build* workflow; the APKs are in the run's Artifacts. Run it by hand with *Publish to a release* ticked to put them on the `android-latest` prerelease.
- **Build it yourself:** JDK 17 and the Android SDK (API 35), then `cd android && ./gradlew assembleFullDebug`. See [android/README.md](android/README.md).
- `Aura-android-demo` comes with 120 days of synthetic data, so you can look around without a strap.

Questions and bug reports: [Issues](https://github.com/gdorgian/aura/issues).

<sub>Aura is not a medical device. Unofficial: not made by or affiliated with WHOOP, Inc. Built on [NOOP](https://github.com/ryanbr/noop). See [LICENSE](LICENSE) and [NOTICE](NOTICE).</sub>

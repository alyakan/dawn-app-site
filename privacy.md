# Privacy Policy — Dawn: Prayer Times & Qibla

*Last updated: 26 December 2026*

Dawn is built to be private by design. This policy describes exactly what the app does with data, on iPhone, Apple Watch and Android.

## What we collect

**Nothing.** Dawn has no accounts, no sign-ups, and no analytics of our own. We (the developer) do not collect or sell any personal data. Dawn has one small server of its own, a relay that fetches the English meaning of the ayahs you open on iPhone (see [Internet use](#internet-use)). Nothing else you do in the app is ever sent to us.

## What stays on your device

- **Location**: if you grant location access, your coordinates are used *on your device* to compute prayer times and the qibla direction. They are never sent to us. You can decline location access entirely and pick a city manually instead.
  - *iPhone*: to show the name of the place you're in, Dawn asks Apple Maps for it, which sends your approximate coordinates to Apple. Searching for a city also asks Apple Maps for suggestions as you type, after the cities built into the app. Apple handles both under [Apple's privacy policy](https://www.apple.com/legal/privacy/).
  - *Android*: places are named from a list of cities built into the app, with no connection. Your coordinates don't leave your phone.
- **Prayer tracking and tasbih counts**: stored on your device.
- **Hifz progress** (your memorization plan, what you know, and your place in Recite): stored on your device.
- **Settings** (calendar preference, notification choices, chosen city): stored on your device.
- **Reminders**: prayer notifications are scheduled locally on your device.
- **Your calendar** (iPhone): if you choose "Add to my calendar" for Ramadan and Eid, Dawn adds the dates you pick to your phone's calendar. It is only allowed to add: it can't read your calendar.

## Sync and backups

- *iPhone and Apple Watch*: if you're signed into iCloud, your prayer tracking, tasbih counts and Hifz progress sync through *your private iCloud* (Apple CloudKit and iCloud storage) so your devices stay in step. This data is accessible only to your Apple account, not to us.
- *Android*: there's no sync. If you have Android backups turned on, Android may include Dawn's data in *your own Google account backup*, so it comes back when you set up a new phone. We can't see that backup.

## Internet use

Prayer times, the qibla and everything else work fully offline. Dawn connects to the internet for only these:

- **Quran recitations**: when you play an ayah in Hifz (or download recitations, on iPhone), the audio comes from [EveryAyah.com](https://everyayah.com). The request names only the reciter and the ayah.
- **The East London Mosque timetable**: if your place is in London and you use the London Unified Timetable (the automatic choice there), Dawn fetches the timetable from [londonprayertimes.com](https://www.londonprayertimes.com). The request names only the year.
- **English meanings** (iPhone): when you open the English meaning of an ayah while online, the text of The Clear Quran® comes through Dawn's own relay, which runs on [Cloudflare](https://www.cloudflare.com/privacypolicy/). The request names only the surah and the ayahs. To stop abuse, the relay counts the requests from each IP address: it keeps the count under a scrambled form of the address, not the address itself, and deletes it after two days. It keeps nothing else.

None of these requests includes your location, your name, or anything else about you. As with any connection, the service that answers can see your device's IP address. We don't receive it from EveryAyah.com or londonprayertimes.com.

## Microphone and speech recognition (optional, iPhone only)

The Hifz recitation check and Recite mode on iPhone can listen while you recite from memory and show which words they heard. They use the microphone and Apple's speech recognition, only while you have started listening, and only if you allow microphone and speech recognition access. The Android app has no microphone features and never asks for the microphone.

- **Where recognition happens:** iOS does not recognize Arabic on the device by default. Unless you turn on the on-device option in Hifz settings, what you recite is sent to **Apple** to be turned into text, and Dawn asks you before the first time. Apple handles it under [Apple's privacy policy](https://www.apple.com/legal/privacy/). The on-device option, when your iPhone supports it, keeps the audio on your device.
- **What we do with it:** nothing. Dawn does not record or keep your audio or the recognized text, and we never receive either. They are used only to mark the words you recited, on your screen.
- **You can decline** microphone and speech access and use Recite with taps instead, or leave the check turned off.

## Optional tips

Dawn shows **no ads** and contains no advertising or analytics SDKs whatsoever.

On iPhone there is an optional "Support Development" page offering a few small one-off tips and an optional recurring pledge (a subscription you can cancel anytime in your App Store subscriptions). Purchases run entirely through Apple's In-App Purchase system: Apple takes the payment and we never see your name, your payment details, or your Apple account. Supporting unlocks nothing — every feature is free either way.

So the app can say thank you, it asks Apple for your own purchase history for these tips and pledges, on your device, to tell whether you've supported recently. That check happens locally and is not reported to us or anyone else.

The Android app has no purchases of any kind.

## Children

Dawn is not directed at children. It contains no ads, no third-party tracking, and no user-generated content.

## Data deletion

Because we hold no data about you, there is nothing for us to delete: the relay's counts go by themselves after two days. You can remove all app data by deleting the app.

- *iPhone*: iCloud-synced data can be removed via Settings → Apple ID → iCloud → Manage Storage.
- *Android*: you can also clear it in Settings → Apps → Dawn → Storage → Clear storage. A copy in your Google backup is managed in your Google account's backup settings.

## Changes

If this policy changes, the updated version will be posted at this address with a new date.

## Contact

Questions about privacy? [Open an issue](https://github.com/alyakan/dawn-app-site/issues) on our support page.

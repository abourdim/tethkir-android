# Play Store listing — Tethkir (تذكير)

Draft copy for Google Play Console "Main store listing" page. Play Console accepts separate translations per language — upload all three.

---

## Metadata (common to all languages)

- **Package name**: `org.workshopdiy.tethkir`
- **Category**: `Books & Reference` (primary), `Education` (secondary if allowed)
- **Tags**: Islamic studies, Arabic, trilingual, education, al-Ghazali
- **Contact email**: `abdelhak.bourdim@gmail.com`
- **Website**: `https://workshop-diy.org`
- **Privacy policy URL**: REQUIRED — host a simple page (see template at end of this file).
- **Content rating**: Everyone (no violence, no gambling, no mature content).
- **Ads**: No.
- **In-app purchases**: No.
- **Data safety**: No data collected, no data shared.

---

## Arabic (ar) — primary

### App name (≤30 chars)
```
تذكير
```

### Short description (≤80 chars)
```
مدير المهام الإسلامي + الملاحظات الآمنة — مدخلات صوتية، مشفر
```

### Full description (≤4000 chars)
```
📝 تذكير

تطبيق إدارة المهام والملاحظات الآمنة بطابع إسلامي. مدخلات صوتية، ملاحظات صور، تشفير متعدد كلمات المرور، مزامنة سحابية اختيارية. قابل للتثبيت كتطبيق ويب تقدمي على Android و iOS.

— من workshop-diy.org
```

---

## English (en)

### App name
```
Tethkir — Tethkir
```

### Short description
```
Islamic task manager + secure notes — voice input, encrypted
```

### Full description
```
📝 Tethkir

Islamic-themed task manager and secure notes app. Voice input, image notes, multi-passphrase encryption, optional cloud sync. PWA-installable on Android and iOS. Designed by a Muslim developer for daily use.

— From workshop-diy.org
```

---

## French (fr)

### App name
```
Tethkir — Tethkir
```

### Short description
```
Gestionnaire de tâches islamique + notes chiffrées — voix, sécurisé
```

### Full description
```
📝 Tethkir

Gestionnaire de tâches au thème islamique et notes sécurisées. Saisie vocale, notes images, chiffrement multi-passphrase, synchronisation cloud optionnelle. Installable comme PWA sur Android et iOS.

— De workshop-diy.org
```

---

## Graphics needed (minimum)

| Asset | Size | Source |
|---|---|---|
| App icon | 512×512 PNG | `store-assets/play-store-icon-512.png` (regenerate per book) |
| Feature graphic | 1024×500 PNG | `store-assets/feature-graphic.png` (render from `feature-graphic.html`) |
| Phone screenshots | min 2, 320–3840px, 16:9 portrait | Capture from emulator / real device |
| 7" tablet screenshots (optional) | min 2, 1024×600+ | Run emulator with tablet profile |

Screenshots to capture (book-specific — adjust list to actual app screens):
1. Home / cover / introduction
2. Main content navigation
3. Reading or interaction mode
4. Quiz or self-assessment (if applicable)
5. Theme switch (optional — shows the 3 variants)

---

## Privacy policy template

Copy to a public page (GitHub Pages works). Change email + date.

```
Privacy Policy — Tethkir
Last updated: 2026-04-27

The Tethkir app does not collect, store, transmit, or share any personal
data. All content is bundled with the app and runs entirely on your device.
The app does not use analytics, advertising networks, crash reporters, or
third-party SDKs.

The app requires no special permissions beyond internet access, which is
used only to load the occasional external link (e.g. workshop-diy.org) if
you tap it — never silently in the background.

If you have questions, contact: abdelhak.bourdim@gmail.com
```

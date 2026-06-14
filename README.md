# MyProfile App 📱 — Tugas 4

Pengembangan **Profile App dari Tugas 3** dengan implementasi **MVVM Pattern**, Edit Profile, dan Dark Mode Toggle.

> Tugas Praktikum Minggu **4** — IF25-22017 Pengembangan Aplikasi Mobile  
> Institut Teknologi Sumatera

---

## Deskripsi Tugas

Mengembangkan Profile App dari minggu lalu dengan fitur:

1. **Implementasi MVVM Pattern** — `ProfileViewModel` dengan `StateFlow`, data class `ProfileUiState`
2. **Fitur Edit Profile** — form edit nama & bio, state hoisting untuk TextField, save button yang update ViewModel
3. **Fitur Dark Mode Toggle** — Switch dark/light mode, state disimpan di ViewModel (persist via Repository)

---

## Struktur Project (MVVM)

```
composeApp/src/commonMain/kotlin/com/example/myprofile/
│
├── App.kt                         ← View: observe ViewModel, render UI
│
├── model/
│   └── ProfileData.kt             ← Data class profil
│
├── data/
│   ├── ProfileUiState.kt          ← UI State class (semua state dalam 1 data class)
│   └── ProfileRepository.kt       ← Repository: persistent storage (multiplatform-settings)
│
├── viewmodel/
│   └── ProfileViewModel.kt        ← ViewModel: StateFlow, event handlers, business logic
│
├── ui/
│   ├── ProfileHeader.kt           ← Composable: Header + Dark Mode Switch
│   ├── InfoItem.kt                ← Composable: Baris info (stateless)
│   ├── ProfileCard.kt             ← Composable: Card generik (stateless)
│   ├── EditProfileForm.kt         ← Composable: Form edit + LabeledTextField (state hoisting)
│   └── SkillChip.kt               ← Composable: Chip skill
│
└── theme/
    └── Theme.kt                   ← AppColors + AppTheme helper (light/dark)
```

---

## Rubrik Penilaian

| Komponen | Bobot | Implementasi |
|----------|-------|-------------|
| ViewModel Implementation | 25% | `ProfileViewModel` dengan `MutableStateFlow` + `StateFlow` |
| UI State Pattern | 20% | `ProfileUiState` data class dengan semua state terpusat |
| State Hoisting | 20% | `LabeledTextField` stateless, state dihoist ke ViewModel |
| Edit Feature | 20% | Form edit nama & bio dengan AnimatedVisibility |
| Code Structure | 15% | Folder ui/, viewmodel/, data/ sesuai MVVM |
| Bonus (+10%) | | Dark mode theme dengan smooth transition |

---

## Alur MVVM

```
Model (ProfileRepository)
  ↓ loadProfile() / saveProfile()
ViewModel (ProfileViewModel)  ←── events: increment(), toggleDarkMode(), saveProfile()
  ↓ uiState: StateFlow<ProfileUiState>
View (App.kt + Composables)   ←── collectAsStateWithLifecycle()
```

---

## Fitur

- **Dark Mode Toggle** — Switch di header, state persist via `multiplatform-settings`
- **Edit Profile** — form edit nama & bio dengan `AnimatedVisibility`
- **State Hoisting** — `LabeledTextField` stateless, menerima `value` + `onValueChange`
- **Save Success Notification** — animasi card hijau saat profil berhasil disimpan

---

## Cara Build

### Android
```bash
./gradlew :composeApp:assembleDebug
```

### Desktop
```bash
./gradlew :composeApp:run
```

---

## Screenshot

| Profile | Edit Form | Dark Mode |
|---------|-----------|-----------|
| ![](screenshots/screenshots_profile.png) | ![](screenshots/screenshots_edit.png) | ![](screenshots/screenshots_darkmode.png) |

![Desktop](screenshots/screenshots_desktop.png)

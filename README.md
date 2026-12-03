# 🐄 Kisan Diary: Dairy Farm Management System

**Kisan Diary** is a mobile app that helps small and medium dairy farmers in Pakistan replace handwritten registers with digital records. Farm owners, staff and workers use it on their phones to manage animals, milk, health, breeding, feed, money (Khata), customers and suppliers, attendance and leave, reports, and an AI assistant. It works in **English and Urdu**.

Built with **Flutter** and **Firebase** as a Final Year Project for the **BS Software Engineering (2023–2027)** degree at **COMSATS University Islamabad, Sahiwal Campus**.

---

## 📦 Repository contents

| File | Description |
|---|---|
| [`kisan_diary.zip`](kisan_diary.zip) | Complete Flutter source code |
| [`Kisan_Diary_Project_Report.pdf`](Kisan_Diary_Report.pdf) | Final project report |
| [`Kisan_Diary_Demo.mp4`](Kisan_Diary_Demo.mp4) | Demo video of the app |

---

## 🎥 Demo video

https://github.com/user-attachments/assets/5fb909ea-fcd0-4006-b5f9-27298ef8c2a1

---

## ✨ Features

- **Animals:** profiles with photos, weight log and milk tests, calves linked to their mother, QR ear-tag scanning, Mark Sold.
- **Milk:** morning and evening records with the daily total on the Home screen.
- **Health:** treatments and vaccinations. FMD, HS, BQ and deworming doses are scheduled automatically for new animals.
- **Breeding:** insemination, pregnancy checks, calving and dry-off; heat and pregnancy-check calendar; repeat breeders are flagged.
- **Feed:** stock in kg, bags or maund, "Feed now" deducts a ration from stock, ration guide calculator, low-feed alerts.
- **Khata (money ledger):** income and expenses with receipt photos; customer and supplier payments, animal sales and salaries in one ledger.
- **Customers and suppliers:** deliveries, purchases, credit balances, fat-based milk price, shareable PDF and text bills.
- **Team:** admin and worker roles, join requests by farm code, staff details, salary and advances, attendance and leave.
- **Analytics:** milk, finance and profit (cost per litre, profit per animal), monthly farm report as a PDF.
- **AI assistant:** a chat that knows the farm's data, with photo and voice input (Google Gemini through Firebase AI Logic).
- **Speak / Scan bill:** say a record or photograph a bill and the matching form opens already filled in.
- **Reminders:** vaccinations, calving, pregnancy checks, expected heat, missing milk entries, low feed and customer payments.
- **Works offline:** Firestore offline persistence with a sync-status banner.
- **English and Urdu:** full right-to-left layout and Urdu PDFs. Dark mode is also available.
- **Backup:** export every farm record to one Excel file.

---

## 🛠️ Tech stack

| Area | Packages / services |
|---|---|
| App | Flutter (Dart), Material 3 |
| State management | `flutter_bloc`, `get_it` |
| Navigation | `go_router` |
| Backend | Firebase Auth, Cloud Firestore, Remote Config, App Check, Firebase AI Logic (Gemini) |
| On-device | `flutter_local_notifications`, `speech_to_text`, `mobile_scanner`, `image_picker` |
| Documents | `pdf`, `printing`, `excel`, `share_plus` |
| Charts and UI | `fl_chart`, `google_fonts`, `shimmer` |

---

## 🚀 Running the project

Android is the only platform that has been tested.

1. Download and extract `kisan_diary.zip`.
2. Install [Flutter](https://docs.flutter.dev/get-started/install) (stable channel) and Android Studio with an emulator.
3. In the extracted folder, run:
   ```bash
   flutter pub get
   flutter run
   ```
4. To use your own Firebase project, run `flutterfire configure` to regenerate the Firebase config files.

The full setup steps, including the App Check debug token, are in `README.md` and `docs/BUILD.md` inside the zip.

---

## 📱 Using the app

1. Register as an **admin** to create a farm. The app shows a **farm code**.
2. Workers register with that farm code and wait for an admin to approve them.
3. Workers see animals, milk, health, breeding and feed, plus their own attendance and leave. Money, customers, suppliers and team management are for admins only.

---

## 👥 Team

- **Hashim Sultan**
- **Hussnain Dawood**
- **Muhammad Farhan** ([@35-Farhan](https://github.com/35-Farhan))

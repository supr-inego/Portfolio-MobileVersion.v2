# 📱 Portfolio Mobile Version v2

A personal portfolio mobile application built using **React Native + Expo (Expo Router)**.

This app presents my profile, skills, hobbies, goals, and projects in a clean and modern mobile interface.

---

## 🚀 Tech Stack

- React Native
- Expo SDK 54
- Expo Router
- TypeScript
- EAS Build (for APK generation)

---

## 📸 Features

- 🌙 Dual theme mode (Night / Neo)
- 👤 Personal information section
- 🎮 Hobbies & interests
- 🎯 Goals (Short & Long term)
- 🛠 Skills overview
- 💬 Mini motivation generator
- 📂 Project modal with GitHub link
- 📞 Contact section (Copy / Call / Email)
- ⬆ Scroll-to-top floating button

---

## 📦 Installation (Run Locally)

Clone the repository:

```bash
git clone https://github.com/supr-inego/Portfolio-MobileVersion.v2.git
cd Portfolio-MobileVersion.v2

Install dependencies:

npm install

Start development server:

npx expo start

Open using:

Expo Go (Android/iOS)

Android Emulator

iOS Simulator

📱 Build APK (Cloud Build – No Local Gradle Needed)

This project uses EAS Build to generate APK files.

Build command:

eas build -p android --profile preview

The build runs in Expo's cloud servers and provides a downloadable APK link.

📂 Project Structure
app/
  ├── _layout.tsx
  ├── index.tsx

assets/
  ├── image.png
  ├── logotype.png
  └── ...

app.json
eas.json
package.json
tsconfig.json
👨‍💻 Author

Cyril Inego Dayak
BS Information Technology Student
GitHub: https://github.com/supr-inego

📌 Notes

Built using Expo managed workflow.

Android/iOS native folders are generated during build (not stored in repo).

Uses New Architecture (required for Reanimated v4).

📄 License

This project is for personal portfolio and educational purposes.


---

If you want, I can also:

- Make it more **minimal**
- Make it more **professional/recruiter-focused**
- Add screenshots section
- Add a live demo badge
- Or make it visually styled with shields/badges 😄

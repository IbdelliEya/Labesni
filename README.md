# Labesni 👗 — Android Clothing Shop App

**Labesni** is a native Android e-commerce app for browsing and buying clothes. Users create an account, explore products by category, pick a size and colour, and manage their cart before checkout.

Built with **Java** and **Firebase** in Android Studio, following an **MVVM** architecture.

---

## ✨ Features

- **Authentication** — sign up and log in with email and password (Firebase Authentication); user profiles stored in Firebase Realtime Database
- **Home screen** — promotional banner slider, product categories and a "Popular" section loaded live from Firebase
- **Shop by category** — dedicated screens for **Men**, **Women** and **Kids**
- **Product details** — image gallery, description, price, **size** and **colour** selection
- **Shopping cart** — add items, change quantities and see the total update instantly (cart saved locally on the device)
- **Smooth navigation** — splash screen, bottom navigation bar and fragment-based screens

## 🛠️ Tech stack

| Layer | Technologies |
|---|---|
| Language | Java 11 |
| UI | XML layouts, View Binding, RecyclerView, Material Components, Chip Navigation Bar |
| Architecture | MVVM — ViewModel, LiveData, Repository |
| Backend | Firebase Authentication, Firebase Realtime Database |
| Images | Glide |
| Local storage | SharedPreferences (TinyDB) + Gson |
| Build | Gradle (Kotlin DSL), Android SDK 35, min SDK 24 |

## 🏗️ Project structure

```
app/src/main/java/com/example/labesni/
├── Activity/      # Screens: Splash, Login, SignUp, Main, Men, Women, Kids, Detail, Cart
├── Adapter/       # RecyclerView adapters: categories, popular items, sizes, colours, cart, slider
├── Domain/        # Data models: ItemsModel, CategoryModel, BannerModel
├── Respository/   # Firebase data access (categories, banners, items)
├── ViewModel/     # Exposes data to the UI with LiveData
└── Helper/        # Cart management and local storage (TinyDB)
```

## 🚀 Getting started

1. Clone the repository
   ```bash
   git clone https://github.com/IbdelliEya/Labesni.git
   ```
2. Open the project in **Android Studio** (Giraffe or newer).
3. Create a Firebase project and add an Android app with the package name `com.example.labesni`.
4. Enable **Email/Password** sign-in in Firebase Authentication.
5. Create a **Realtime Database** with the nodes `Category`, `Banner` and `Items`.
6. Download your own `google-services.json` and place it in the `app/` folder.
7. Run the app on an emulator or an Android device (API 24+).

## 👩‍💻 Team

Developed by **Eya Ibdelli** and **Aya Taboubi** as a university project at ISAMM (Higher Institute of Multimedia Arts of Manouba, Tunisia).

## 📄 License

This project was created for educational purposes.

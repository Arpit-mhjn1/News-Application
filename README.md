# News Application 📰

An Android application built in Java that fetches and displays the latest top headlines using the [NewsAPI](https://newsapi.org/). Users can browse headlines with summary descriptions, publication details, and image thumbnails, and tap any article to read the full story within an in-app WebView.

---

## ✨ Features

- **Top Headlines**: Fetches real-time news headlines dynamically via NewsAPI.
- **Rich News Feed**: Displays article titles, descriptions, authors, publication dates, and thumbnails inside an optimized `RecyclerView`.
- **Fast Networking & Image Loading**: Powered by the Fast Android Networking library with Jackson parser for efficient JSON handling and responsive image caching (`ANImageView`).
- **In-App Article Viewer**: Seamlessly opens full news articles in an integrated `WebView` without leaving the app.
- **Loading State Feedback**: Clean progress indicators while fetching live news data.

---

## 🛠️ Tech Stack & Libraries

- **Language**: Java
- **Platform**: Android (Min SDK: 24 / Target SDK: 34)
- **Architecture**: Android Activities with Adapter-ViewHolder pattern
- **Networking & Parsing**:
  - [Fast Android Networking (FAN)](https://github.com/amitshekhariitbhu/Fast-Android-Networking)
  - Jackson Parser Factory
  - Volley
- **UI Components**:
  - AndroidX RecyclerView & ConstraintLayout
  - Google Material Components
  - In-App `WebView`

---

## 📁 Project Structure

```
NewsApplication/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/newsapplication/
│   │   │   │   ├── ArticleAdapter.java       # RecyclerView adapter for news list
│   │   │   │   ├── MainActivity.java         # Main screen fetching news from NewsAPI
│   │   │   │   ├── NewsArticle.java          # Model class for news article data
│   │   │   │   └── WebActivity.java          # WebView activity displaying full article
│   │   │   ├── res/                          # XML layouts, drawables, and themes
│   │   │   └── AndroidManifest.xml
│   │   └── test/
│   └── build.gradle.kts                      # App module build configuration
├── gradle/                                   # Gradle wrapper files
├── build.gradle.kts                          # Root project build configuration
└── settings.gradle.kts                       # Project settings & repositories
```

---

## 🚀 Getting Started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (Hedgehog or newer recommended)
- Android SDK 34 installed
- Java Development Kit (JDK 8 or 17)
- An active API key from [NewsAPI.org](https://newsapi.org/)

### Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Arpit-mhjn1/News-Application.git
   cd News-Application
   ```

2. **Open in Android Studio**:
   - Launch Android Studio.
   - Select **Open** and choose the cloned `News-Application` directory.
   - Allow Gradle to sync dependencies.

3. **Configure NewsAPI Key**:
   - Sign up at [NewsAPI.org](https://newsapi.org/) to get a free API key.
   - Open `app/src/main/java/com/example/newsapplication/MainActivity.java`.
   - Update the `API_KEY` variable with your own key:
     ```java
     private static String API_KEY = "YOUR_NEWS_API_KEY";
     ```

4. **Run the App**:
   - Connect an Android device with USB debugging enabled or launch an Android Virtual Device (AVD).
   - Click the **Run** button (or `Shift + F10`) in Android Studio.

---

## 👥 Team Members
   - Devanshu Thakur
   - Arpit Mahajan
   - Dakshit Arora
   - Jashanpreet Singh

---

## 📸 Screenshots

![News Application Screenshot 1](Screenshot.jpeg)
![News Application Screenshot 2](Picture1.png)
![News Application Screenshot 3](Picture2.png)
![News Application Screenshot 4](Picture3.png)
![News Application Screenshot 5](Picture4.png)

---

## 📜 License

This project is open source and available under the [MIT License](LICENSE).

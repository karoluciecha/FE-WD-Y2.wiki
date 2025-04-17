# 🌿 Planting Habits – User Guide

Welcome to **Planting Habits**, your personal habit-tracking companion designed to help you grow healthy habits through a motivational interface. Whether you're building a plant care routine or developing any recurring habit, this app is here to help!

---

## 🔗 Link to App  
Access the app online at:  
👉 [Link to Firebase project](https://planting-habits.web.app/home)

---

## 📱 Getting Started

### 1. **Set Up Your Profile**
Before you can begin using the app, you'll need to personalize it by entering your name.

To do this:
- Open the app and navigate to the Settings section.
- Enter your name in the provided input field.

🚨 **Important**

Your name is required to enable full functionality of the app. Until it is provided, features such as adding, tracking, or editing habits will remain **disabled**. This ensures your habit data is properly stored and linked to your profile.

---

## 🏠 Home Page

- 🌤 **Dynamic Quotes** – See an uplifting quote every time you visit.
- ⚙️ **Settings** – Toggle dark/light theme, change current user and view debug info like platform name.
- 🚀 **Navigation** – Use the bottom tab bar to access:

  - **Track Now Page**
  - **Calendar View**
  - **Earned Achievements**
  - **Edit Your Habits**

---

## ✅ Track Now

Log your habits for today.

- 📋 View a list of habits due **today**.
- 📊 A progress bar shows how much you’ve completed.
- ☑️ Check off habits to update progress.
- 🏁 Completed habits **stay visible** until the next day to avoid confusion.
- 🔒 Once logged, habits are marked to prevent duplicates.

---

## 📅 Calendar View

Visualize your habit streaks and upcoming logs.

- 🗓️ Calendar displays **dots** for days with scheduled habits.
- 📌 Clicking a day shows:
  - All due habits
  - Their expected occurrence index, e.g., _“23 of 100”_
- 📉 Missed logs extend the schedule, so your goals stay achievable.

---

## 🏆 Hall of Fame

Celebrate your progress!

- 🎖️ Every habit shows a **level-based emblem**.
- 🌟 Gold background for completed habits.
- 🖼️ Click emblems for details:
  - Habit name & description
  - Start date
  - Logging frequency
  - Current vs desired level
  - Total logs vs required logs
  - Remaining logs to level up

---

## ✏️ Edit Habits

Manage your current habits.

- 📋 **View Habit List** – Browse all your habits, whether they are active or completed, for easy access and management.
- ➕ **Add Habit** – Create new routines with:
  - Name & optional description
  - Frequency (daily, weekly, etc.)
  - Level (1 - 10)
  - Start date
- 🔁 **Edit Habit** – Modify existing details.
- 🗑️ **Delete Habit** – Remove habits anytime.

---
## 💾 Data & Theme

- 🔐 All data is stored **locally** using `@ionic/storage-angular`.
- 🌗 Theme preference is remembered even after refresh.
- 🧠 All habit logic is handled in a **shared service** to ensure consistency across the app.
- 👤 Habit data is **user-specific** and stored separately based on the username.

---

## ⚙️ PWA Features

This app is a **Progressive Web App**:

- ✅ Works offline after first load.
- 🖥️ Compatible with desktop and mobile.
- 📲 Installable on mobile via “Add to Home Screen”.

---

## 💡 Tips

- Keep logging consistently to reach the **highest level**.
- Habits with `0 logs` will not appear in the Hall of Fame.
- Missed logs don’t reset your progress – just delay the next ones.

---

## 📣 Feedback

If you find a bug or want to suggest improvements, feel free to open an [issue on GitHub](https://github.com/karoluciecha/FE-WD-Y2/issues) or contact the [developer](https://github.com/karoluciecha) directly.
# Gradient Button – Jetpack Compose

A simple Android project demonstrating how to create gradient-style buttons using **Kotlin and Jetpack Compose**.

This project explores custom button styling and gradient backgrounds to create visually appealing and reusable UI components.

## ✨ Features

- **Gradient Background:** Create buttons with gradient color backgrounds.
- **Custom UI Styling:** Customize button appearance using Jetpack Compose.
- **Reusable Components:** Structure button UI for reuse across screens.
- **Declarative UI:** Build the interface using Jetpack Compose.
- **Modern Android Development:** Use Kotlin and modern Compose UI practices.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Primary programming language |
| Jetpack Compose | Declarative UI development |
| Material 3 | UI components and styling |
| Gradle Kotlin DSL | Build configuration |

## 🎨 Gradient Button Implementation

Jetpack Compose provides `Brush` for creating gradient backgrounds.

Example:

```kotlin
val gradientBrush = Brush.horizontalGradient(
    colors = listOf(
        Color(0xFF6200EE),
        Color(0xFF03DAC5)
    )
)

Button(
    onClick = { /* Handle click */ },
    colors = ButtonDefaults.buttonColors(
        containerColor = Color.Transparent
    ),
    modifier = Modifier
        .background(
            brush = gradientBrush,
            shape = RoundedCornerShape(12.dp)
        )
) {
    Text(
        text = "Gradient Button",
        color = Color.White
    )
}
```

## 🚀 Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/MagdyDeveloper007/GradiantButton.git
   ```

2. Open the project in Android Studio.
3. Sync the Gradle project.
4. Run the application on an Android device or emulator.

## 🎯 Learning Objectives

- Working with gradients in Jetpack Compose.
- Using `Brush` to create custom backgrounds.
- Customizing Material button appearance.
- Applying shapes and rounded corners.
- Building reusable UI components.

## 👨‍💻 Author

**Magdy Mohamed**

Android Developer | Kotlin | Java | Jetpack Compose

- GitHub: [MagdyDeveloper007](https://github.com/MagdyDeveloper007)
- LinkedIn: [Magdy Mohamed](https://www.linkedin.com/in/magdy-mohamed-140060111/)

---

*An educational Android project exploring custom gradient button designs with Jetpack Compose.*

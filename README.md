# Gym Assistant v2 (Kotlin + Jetpack Compose)

- **Equipment** tab: photo -> Claude vision -> usage / form / mistakes.
- **Workout** tab: on-device pose detection. Reps are counted ONLY when depth is reached and posture is correct.
  Wrong posture paints the affected body parts RED live; each rep is logged as correct or wrong with the reason.
- **History** tab: saved sessions + AI coaching tips.

Setup: open in Android Studio, add `ANTHROPIC_API_KEY=...` to local.properties, run.

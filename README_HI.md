# SUPER JARVIS – Android Starter Project

यह शुरुआती Android Kotlin project है: कैमरा फोटो लेता है, सवाल पूछता है, backend को फोटो भेजता है और जवाब हिंदी में बोलता है।

## जरूरी बातें
- यह source-code starter है, पहले से compiled APK नहीं।
- OpenAI API key केवल backend hosting provider के Secret/Environment Variables में रखें। GitHub, Android app या ChatGPT में कभी न डालें।
- OpenAI API billing, ChatGPT subscription से अलग होती है।
- यह एक फोटो पर सवाल-जवाब करता है; लगातार live camera या हमेशा सुनने वाला wake word अभी शामिल नहीं है।

## Backend
`backend` folder को किसी Node.js hosting service पर deploy करें। Environment variable `OPENAI_API_KEY` सेट करें।
Deploy होने पर HTTPS URL मिलेगा। उसे `MainActivity.kt` के `BACKEND_URL` में डालें।

## Android cloud build
GitHub repository में project files upload करें। GitHub Actions workflow `.github/workflows/android-apk.yml` Android debug APK build करके artifact के रूप में upload करेगा।

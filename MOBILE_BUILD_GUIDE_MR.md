# JARVIS Marathi — मोबाइलवरून APK तयार करण्याची पद्धत

तुमच्याकडे फक्त Android फोन असल्यास GitHub Actions वापरून APK तयार करा. PC आवश्यक नाही.

## 1) GitHub खाते
1. Chrome मध्ये https://github.com उघडा आणि Sign up / Sign in करा.
2. `New repository` निवडा.
3. Repository नाव `jarvis-marathi` ठेवा. Public किंवा Private निवडू शकता.
4. `Add a README file` निवडून `Create repository` करा.

## 2) Source upload
1. Repository मध्ये `Add file` → `Upload files` निवडा.
2. या ZIP मधील `JarvisAndroid` फोल्डरच्या आतल्या सर्व फाइल्स/फोल्डर्स upload करा. `.github` फोल्डरही upload होणे आवश्यक आहे.
3. फाइल्स repository च्या root मध्ये दिसल्या पाहिजेत: `app`, `.github`, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`.
4. `Commit changes` करा.

टीप: ZIP फाइल स्वतः repository मध्ये ठेवू नका; आधी extract करून आतल्या फाइल्स upload करा. Android/Chrome file picker मध्ये hidden `.github` फोल्डर दिसत नसेल, तर GitHub website वर `Add file` → `Create new file` करून `.github/workflows/android.yml` हा path तयार करा आणि या ZIP मधील त्याच नावाच्या फाइलचा मजकूर paste करा.

## 3) APK build
1. Repository मधील `Actions` tab उघडा.
2. `Build JARVIS Android APK` workflow निवडा.
3. `Run workflow` → `Run workflow` दाबा.
4. Build पूर्ण झाल्यावर workflow run उघडा.
5. खाली `Artifacts` मध्ये `JARVIS-Marathi-debug-apk` वर tap करून APK download करा.

## 4) Install
1. Download झालेली artifact ZIP extract करा.
2. `app-debug.apk` वर tap करा.
3. Android विचारल्यास Chrome/Files साठी `Install unknown apps` परवानगी द्या.
4. Install करून JARVIS उघडा आणि Microphone permission द्या.

## महत्त्वाच्या मर्यादा
- हा debug APK आहे, Play Store release build नाही.
- “Hey Jarvis” हा prototype फक्त app उघडा असताना आणि ऐकणे सुरू केले असताना काम करतो; screen-off/background मध्ये सतत ऐकत नाही.
- AI chat साठी स्वतःची OpenAI API key अॅपमध्ये द्यावी लागू शकते; API वापराचे शुल्क वेगळे असते. API key कोणालाही शेअर करू नका.

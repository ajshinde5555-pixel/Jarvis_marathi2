# JARVIS AI MARATHI

Android साठी Kotlin आधारित सुरुवातीचा JARVIS AI प्रोजेक्ट.

## सध्या उपलब्ध
- मराठी speech-to-text (माइक बटण दाबून)
- Android Text-to-Speech
- OpenAI Chat Completions API जोडणी
- YouTube, Google, SketchUp Web आणि Autodesk वेबसाइट उघडण्याच्या कमांड
- GitHub Actions मधून APK build

## महत्त्वाच्या मर्यादा
- हा पहिला working starter build आहे; पूर्ण movie-style JARVIS नाही.
- "Hey JARVIS" सतत background मध्ये ऐकणे अजून जोडलेले नाही. Android battery/privacy मर्यादांमुळे त्यासाठी स्वतंत्र foreground service, notification आणि अधिक चाचणी लागते.
- कॉल/मेसेज/अलार्म यांसारख्या कृतींसाठी पुढील आवृत्तीत स्पष्ट परवानग्या आणि confirmation जोडणे आवश्यक आहे.
- OpenAI API वापरण्यासाठी API billing/credits आवश्यक असू शकतात. ChatGPT subscription आणि API billing वेगळे असतात.
- API key या starter app मध्ये फोनच्या app preferences मध्ये साठवली जाते; संवेदनशील production वापरासाठी अधिक सुरक्षित backend वापरा.

## APK तयार करण्याची पद्धत (मोबाइलवरून)
1. GitHub वर नवीन public किंवा private repository तयार करा.
2. या ZIP मधील सर्व फाइल्स repository मध्ये upload करा. `.github/workflows/android.yml` ही path तशीच ठेवा.
3. GitHub मधील Actions tab उघडा. Workflow run पूर्ण होऊ द्या.
4. पूर्ण झाल्यावर `JARVIS-AI-MARATHI-APK` artifact डाउनलोड करा.
5. ZIP extract करून `app-debug.apk` install करा.
6. App उघडून microphone permission द्या आणि OpenAI API Key सेट करा.

## API Key
OpenAI Platform मधून API key तयार करा. ती कोणालाही पाठवू नका किंवा GitHub मध्ये commit करू नका.

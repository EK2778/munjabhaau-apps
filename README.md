# मुंजाभाऊ यांची ॲप्स — GitHub Pages वेबसाईट

मुंजाभाऊ निवृत्ती गायकवाड यांच्या सर्व Android ॲप्सची मोफत वेबसाईट.
`index.html` मध्ये प्रत्येक ॲपचे कार्ड (नाव, मराठी माहिती, आवृत्ती, आकार, डाउनलोड बटण) आहे.

## ॲप्सची यादी (12 ॲप्स, एकूण 86.72 MB)

| ॲप | आवृत्ती | आकार | फाइल |
|---|---|---|---|
| कापूस वेचणी | 26.0 | 17.16 MB | `apps/kapus-vechani.apk` |
| शेती खर्च | 2.0 | 17.03 MB | `apps/sheti-kharch.apk` |
| एकादशी आठवण | 1.0 | 6.08 MB | `apps/ekadashi-aathavan.apk` |
| कॉपी सेव | 2.0 | 5.75 MB | `apps/copy-save.apk` |
| आकाशवाणी रेडिओ | 10.0 | 5.81 MB | `apps/akashvani-radio.apk` |
| वेळ सांगा | 5.0 | 3.50 MB | `apps/vel-sanga.apk` |
| बॅटरी सांगा | 2.0 | 546 KB | `apps/battery-sanga.apk` |
| कॅल्क्युलेटर | 5.0 | 4.47 MB | `apps/calculator.apk` |
| जमीन मोजणी | 1.0 | 6.80 MB | `apps/jamin-mojani.apk` |
| माझी गुंतवणूक | 5.0 | 8.90 MB | `apps/majhi-guntavanuk.apk` |
| कॉल हिस्ट्री सिंक | 3.0 | 5.27 MB | `apps/call-history-sync.apk` |
| कॉल नाव सांगा | 6.0 | 5.39 MB | `apps/call-nav-sanga.apk` |

रद्द केलेले ‘दस्तऐवज स्कॅनर’ व ‘AI स्टुडिओ’ या यादीत नाहीत.

## GitHub मर्यादा तपासणी

- सर्वात मोठी फाइल: कापूस वेचणी (17.16 MB) — GitHub च्या १०० MB एक-फाइल मर्यादेपेक्षा खूप लहान. ✅
- GitHub वेबवरून अपलोड करताना एक फाइल २५ MB पर्यंत चालते; सर्व APK त्यापेक्षाही लहान आहेत. ✅
- संपूर्ण repository आकार: सुमारे 86.72 MB — GitHub Pages च्या १ GB मर्यादेत सहज बसतो. ✅
- लक्षात ठेवा: नवीन आवृत्ती टाकताना जुनी APK त्याच फाइलवर बदलली तरी Git इतिहासात जुनी प्रत राहते, त्यामुळे repository हळूहळू वाढेल. तरीही अनेक वर्षे अडचण येणार नाही.

## GitHub वर टाकण्याच्या पायऱ्या

1. GitHub वर लॉगिन करून नवीन **Public** repository तयार करा. नाव सुचवलेले: **`munjabhaau-apps`**
   (वेबसाईटचा पत्ता होईल: `https://<github-username>.github.io/munjabhaau-apps/`)
2. या फोल्डरमधील सर्व फाइल्स (`index.html`, `apps/`, `icons/`, `README.md`, `.nojekyll`) त्या repository मध्ये अपलोड करा.
   - वेबवरून: repository → **Add file → Upload files** → फाइल्स ओढून टाका → **Commit changes**.
   - किंवा संगणकावरून: `git init`, `git add .`, `git commit`, `git push`.
3. Repository मध्ये **Settings → Pages** उघडा.
4. **Build and deployment → Source: Deploy from a branch** निवडा.
5. **Branch: `main`** आणि फोल्डर **`/ (root)`** निवडून **Save** दाबा.
6. काही मिनिटांत वेबसाईट तयार होईल. पत्ता Settings → Pages मध्ये दिसेल.
7. नवीन ॲप किंवा नवीन आवृत्ती आल्यावर: `apps/` मध्ये APK बदला/टाका, `index.html` मध्ये कार्डची आवृत्ती व आकार बदला आणि पुन्हा Commit करा. वेबसाईट आपोआप अद्ययावत होईल.

## टीप

- ही ॲप्स debug-signed आहेत; install करताना मोबाईल ‘Unknown apps’ परवानगी विचारेल. वेबसाईटवर तसे स्पष्ट लिहिले आहे.
- Google Sign-In असलेली ॲप्स (कापूस वेचणी, शेती खर्च, कॉपी सेव, माझी गुंतवणूक, कॉल हिस्ट्री सिंक) सध्या फक्त test user म्हणून जोडलेल्या खात्यावर लॉगिन होतील; इतरांना वापरायचे असल्यास OAuth consent Production वर न्यावा लागेल.

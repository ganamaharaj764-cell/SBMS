SBMS Android APK Project

ఈ ZIP లో మీ index.html ను Android WebView యాప్‌గా తెరవడానికి కావలసిన Android project ఉంది.

ముఖ్య గమనిక:
1. ఇది APK source project మాత్రమే; ఈ వాతావరణంలో Android SDK/Gradle build tools లేవు కాబట్టి APK binary ఇంకా తయారు కాలేదు.
2. ఈ ప్రస్తుత HTML లో నిజమైన Owner Login లేదు; Orders/Rates/Accounts cloud database లో save కావు. యాప్‌ను APKగా wrap చేయడం వల్ల ఇవి ఆటోమేటిక్‌గా cloud sync కావు.
3. Supabase project configure చేసిన తర్వాతే Owner authentication + secure cloud sync కలపాలి. Database password లేదా service_role key ను HTML/app లో పెట్టకూడదు.

Cloud build (GitHub):
1. ZIP extract చేసి GitHub లో కొత్త repository create చేయండి.
2. ఈ folder లోని files అన్నీ repository కి upload చేసి main branch లో commit చేయండి.
3. GitHub repository > Actions > Build SBMS APK > Run workflow.
4. Build పూర్తయ్యాక SBMS-debug-APK artifact download చేయండి.
5. Android లో APK install చేయడానికి ముందుగా Settings లో ఈ source నుండి install permission ఇవ్వాలి.

Package: com.sbms.shop
App name: SBMS Meat Shop

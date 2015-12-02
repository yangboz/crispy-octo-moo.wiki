TODO List(deploy mobile app to google play);

0.Apply Google/Ionic Analysis feature;

Google Analytics: https://www.google.com/analytics/web/?et&authuser=0#management/Settings/a70169433w107349951p111828009/%3Fm.page%3DTrackingCode/

Ionic Google Analytics: https://blog.nraboy.com/2014/06/using-google-analytics-ionicframework/

1.Generate Ionic Android APK.

1.0.Native Android facebook app tutorials:

@see: https://github.com/Wizcorp/phonegap-facebook-plugin/blob/master/platforms/android/README.md

sudo cordova -d plugin add /Volumes/Transcend/github/phonegap-facebook-plugin --variable APP_ID="759417430835351" --variable APP_NAME="snap415"
    
1.1.Testing:

    ionic platform add ios
    ionic build ios
    ionic emulate ios
    ionic platform add android 
    ionic build ios
    ionic emulate ios

1.2.With cordova facebook login,see: https://ionicthemes.com/tutorials/about/native-facebook-login-with-ionic-framework

    $ git clone https://github.com/Wizcorp/phonegap-facebook-plugin.git
Mulah: 

    cordova -d plugin add /github/phonegap-facebook-plugin --variable APP_ID="com.ionicframework.ionicwebapp807424" --variable APP_NAME="Mulah"

1.3.Building:

    cd IonicWebApp/platforms/android/
    brew install android-sdk
    gradle build -x lint

Issues:

http://stackoverflow.com/questions/31748218/google-analytics-with-ionic

2.Submit with Google Play guidance.

3.Disable deal feature

4.Add user question submission

5.Add app description and screenshots 

6.Implement basic Facebook posts filtering on selected tax benefit/credit categories

7.User data backup from AWS
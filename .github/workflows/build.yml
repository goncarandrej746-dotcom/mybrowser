name: Build APK
on: [push, workflow_dispatch]
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - env:
          GH_TOKEN: ${{ github.token }}
        run: |
          unzip -o app.zip
          mkdir -p out gen
          BT=$(ls -d "$ANDROID_HOME"/build-tools/* | sort -V | tail -1)
          SDK=$(ls "$ANDROID_HOME"/platforms/android-*/android.jar | sort -V | tail -1)
          "$BT"/aapt2 compile --dir res -o res.zip
          "$BT"/aapt2 link -I "$SDK" --manifest AndroidManifest.xml --java gen -o app.apk res.zip
          javac -encoding utf-8 -source 8 -target 8 -classpath "$SDK" -d out Main.java gen/app/mybrowser/R.java
          "$BT"/d8 --min-api 29 --lib "$SDK" --output . out/app/mybrowser/*.class
          zip app.apk classes.dex
          "$BT"/zipalign -f 4 app.apk aligned.apk
          keytool -genkeypair -keystore key.p12 -storepass android123 -keypass android123 \
            -alias key -keyalg RSA -keysize 2048 -validity 10000 -dname CN=MyBrowser
          "$BT"/apksigner sign --ks key.p12 --ks-pass pass:android123 --out MyBrowser.apk aligned.apk
          gh release create "v$GITHUB_RUN_NUMBER" MyBrowser.apk --title "MyBrowser $GITHUB_RUN_NUMBER" --notes "APK"

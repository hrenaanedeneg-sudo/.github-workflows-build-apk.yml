name: Build Flutter APK

on:
  push:
    branches: [ main, master ]
  pull_request:
    branches: [ main, master ]
  workflow_dispatch:  # Permette di eseguire manualmente

jobs:
  build-apk:
    runs-on: ubuntu-latest
    
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Setup Java
      uses: actions/setup-java@v4
      with:
        distribution: 'zulu'
        java-version: '17'
        
    - name: Setup Flutter
      uses: subosito/flutter-action@v2
      with:
        flutter-version: '3.27.0'
        channel: 'stable'
        
    - name: Install dependencies
      run: flutter pub get
      
    - name: Build APK (debug)
      run: flutter build apk --debug
      
    - name: Upload APK artifact
      uses: actions/upload-artifact@v4
      with:
        name: fitspot-debug-apk
        path: build/app/outputs/flutter-apk/app-debug.apk
        retention-days: 30

        name: VirAL APK

on:
  workflow_dispatch:
    inputs:
      ad_text:
        description: 'Текст рекламной кнопки (необязательно)'
        type: string
        required: false
      ad_url:
        description: 'HTTPS-ссылка рекламодателя (необязательно)'
        type: string
        required: false

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: android-actions/setup-android@v3

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Создать приложение и собрать APK
        env:
          AD_TEXT: ${{ inputs.ad_text }}
          AD_URL: ${{ inputs.ad_url }}
        run: |
          sdkmanager 'platforms;android-35' 'build-tools;34.0.0'
          mkdir -p src/main/java/com/zvv/viral src/main/assets src/main/res/drawable
          printf '%s' "$AD_TEXT" > src/main/assets/ad_text
          printf '%s' "$AD_URL" > src/main/assets/ad_url
          echo 'android.useAndroidX=true' > gradle.properties

          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          rootProject.name = 'VirAL'
          EOF

          cat > build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.7.3' }
          android {
              namespace 'com.zvv.viral'
              compileSdk 35
              defaultConfig {
                  applicationId 'com.zvv.viral'
                  minSdk 23
                  targetSdk 35
                  versionCode 1
                  versionName '1.0'
              }
          }
          dependencies { implementation 'androidx.browser:browser:1.8.0' }
          EOF

          cat > src/main/res/drawable/viral.xml <<'EOF'
          <vector xmlns:android="http://schemas.android.com/apk/res/android"
              android:width="48dp" android:height="48dp"
              android:viewportWidth="48" android:viewportHeight="48">
              <path android:fillColor="#19334B" android:pathData="M0,0h48v48H0z"/>
              <path android:fillColor="#71EDB2" android:pathData="M8,11h7l9,22l9,-22h7L27,40h-6z"/>
          </vector>
          EOF

          cat > src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
              <application android:label="VirAL" android:icon="@drawable/viral"
                  android:theme="@android:style/Theme.Material.Light.NoActionBar">
                  <activity android:name=".MainActivity" android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN"/>
                          <category android:name="android.intent.category.LAUNCHER"/>
                      </intent-filter>
                  </activity>
              </application>
          </manifest>
          EOF

          cat > src/main/java/com/zvv/viral/MainActivity.java <<'EOF'
          package com.zvv.viral;

          import android.app.Activity;
          import android.app.PendingIntent;
          import android.content.ActivityNotFoundException;
          import android.content.Intent;
          import android.net.Uri;
          import android.os.Bundle;
          import android.text.TextUtils;
          import android.view.Gravity;
          import android.widget.*;
          import androidx.browser.customtabs.CustomTabsIntent;
          import java.io.*;
          import java.nio.charset.StandardCharsets;

          public final class MainActivity extends Activity {
              private static final Uri ARENA = Uri.parse("https://arena.ai/");
              private static final String EMAIL = "zvv.yar@gmail.com";
              private LinearLayout page;

              @Override protected void onCreate(Bundle state) {
                  super.onCreate(state);

                  ScrollView scroll = new ScrollView(this);
                  scroll.setFillViewport(true);
                  scroll.setFitsSystemWindows(true);
                  page = new LinearLayout(this);
                  page.setOrientation(LinearLayout.VERTICAL);
                  page.setGravity(Gravity.CENTER);
                  int p = Math.round(24 * getResources().getDisplayMetrics().density);
                  page.setPadding(p, p, p, p);
                  scroll.addView(page);
                  setContentView(scroll);

                  text("VirAL", 32);
                  button("Открыть Arena.ai", () -> open(ARENA));

                  String label = setting("ad_text");
                  Uri ad = Uri.parse(setting("ad_url"));
                  if (!label.isEmpty() && "https".equalsIgnoreCase(ad.getScheme())
                          && !TextUtils.isEmpty(ad.getHost())) {
                      button("Реклама · " + label, () -> open(ad));
                  }

                  button("Разместить рекламу", this::contact);
                  text("© Viktor Z. (Z.V.V) — приложение VirAL\n" + EMAIL, 16);

                  // Не открываем сайт повторно при повороте экрана или возврате.
                  if (state == null) open(ARENA);
              }

              private void open(Uri url) {
                  try {
                      PendingIntent inquiry = PendingIntent.getActivity(
                          this, 0, mailIntent(), PendingIntent.FLAG_IMMUTABLE);
                      new CustomTabsIntent.Builder()
                          .setShowTitle(true)
                          .addMenuItem("Разместить рекламу в VirAL", inquiry)
                          .build().launchUrl(this, url);
                  } catch (ActivityNotFoundException e) {
                      toast("Для открытия ссылки нужен браузер.");
                  }
              }

              private Intent mailIntent() {
                  return new Intent(Intent.ACTION_SENDTO, Uri.parse("mailto:" + EMAIL
                      + "?subject=" + Uri.encode("Размещение рекламы в VirAL")));
              }

              private void contact() {
                  try { startActivity(mailIntent()); }
                  catch (ActivityNotFoundException e) { toast("Напишите на " + EMAIL); }
              }

              private String setting(String name) {
                  try (BufferedReader r = new BufferedReader(new InputStreamReader(
                          getAssets().open(name), StandardCharsets.UTF_8))) {
                      String line = r.readLine();
                      return line == null ? "" : line.trim();
                  } catch (IOException e) { return ""; }
              }

              private void button(String label, Runnable action) {
                  Button b = new Button(this);
                  b.setAllCaps(false);
                  b.setText(label);
                  b.setOnClickListener(v -> action.run());
                  page.addView(b);
              }

              private void text(String value, int size) {
                  TextView t = new TextView(this);
                  t.setText(value);
                  t.setTextSize(size);
                  t.setGravity(Gravity.CENTER);
                  t.setTextIsSelectable(true);
                  page.addView(t);
              }

              private void toast(String value) {
                  Toast.makeText(this, value, Toast.LENGTH_LONG).show();
              }
          }
          EOF

          gradle --no-daemon assembleDebug
          cp build/outputs/apk/debug/*.apk VirAL.apk

      - uses: actions/upload-artifact@v4
        with:
          name: VirAL-APK
          path: VirAL.apk

# Khotwati
تطبيق خطوتي لعد الخطوات والقفزات والسعرات الحراريه - صانع التطبيق محمد احمد 3. 

name: بناء تطبيق خطوتي

on:
  workflow_dispatch:
  push:
    paths:
      - "Khotwati_Mobile_Project.zip"
      - ".github/workflows/build.yml"

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: تثبيت Gradle
        run: |
          wget -q https://services.gradle.org/distributions/gradle-8.9-bin.zip
          unzip -q gradle-8.9-bin.zip -d "$HOME"
          echo "$HOME/gradle-8.9/bin" >> "$GITHUB_PATH"

      - name: استخراج المشروع
        run: |
          mkdir -p extracted
          unzip -q Khotwati_Mobile_Project.zip -d extracted
          test -f extracted/settings.gradle.kts

      - name: بناء APK
        run: |
          cd extracted
          gradle assembleDebug

      - uses: actions/upload-artifact@v4
        with:
          name: Khotwati-APK
          path: extracted/app/build/outputs/apk/debug/app-debug.apk

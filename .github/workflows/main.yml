name: macOS Screen Operations

on:
  workflow_dispatch:

jobs:
  macos-screen-job:
    runs-on: macos-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      # 1. Arka planda screen oturumu başlatma (|| true ile exit code 1 engellendi)
      - name: Start background process with screen CLI
        run: |
          screen -dmS app-session bash -c "echo 'Arka plan servisi basladi' > app.log 2>&1 && sleep 60"
          screen -ls || true
          sleep 1
          cat app.log

      # 2. Örnek arayüz uygulaması açma
      - name: Launch sample GUI app
        run: |
          open -a Calculator
          sleep 3

      # 3. Güvenli ekran görüntüsü alma
      - name: Capture screenshot safely
        if: always()
        run: |
          screencapture -x screenshot.png || echo "Ekran goruntusu izni kisitli, adim atlandi."

      # 4. Varsa alınan ekran görüntüsünü kaydetme
      - name: Upload screenshot
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: macos-screen-outputs
          path: screenshot.png
          if-no-files-found: ignore

      # 5. Canlı SSH / VNC bağlantısı açma
      - name: Open live tmate SSH/VNC tunnel
        uses: mxschmitt/action-tmate@v3
        with:
          limit-access-to-actor: true

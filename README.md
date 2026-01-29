# Mini 3D App

Basit Three.js demo: tarayıcıda dönen ve tıklayınca renk değiştiren 3D küp.

Çalıştırma:

```bash
cd ~/Desktop/mini-3d-app
python3 -m http.server 8000
# veya
npx http-server -p 8000
```

Aç: http://localhost:8000

GitHub Pages yayınlama (özet):
1. GitHub üzerinde boş repo oluştur (ör. `mini-3d-app`).
2. Aşağıdaki komutlarla remote ekleyip push edin.

```bash
git remote add origin https://github.com/<kullaniciadi>/mini-3d-app.git
git branch -M main
git push -u origin main
```
3. GitHub repo ayarlarından *Pages* bölümünü açıp `main` branch ve `/ (root)` seçip kaydedin.
4. Birkaç dakika sonra `https://<kullaniciadi>.github.io/mini-3d-app/` adresinde yayında olur.

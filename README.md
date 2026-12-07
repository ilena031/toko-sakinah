# Toko Sakinah Online

An e-commerce web app for **Toko Sakinah**, a small shop in Palembang that sells school uniforms and Hajj souvenirs. It moves the shop from WhatsApp orders to its own site, with online payment and a **webcam body scanner that recommends a uniform size**.

Built solo, March–June 2026.

![Homepage preview](data/preview-homepage.png)

## Features

**For customers**
- Product catalog with categories and school levels (TK, SD, SMP, SMA, adult)
- Cart, checkout, and online payment through **Midtrans Snap**, with a webhook that updates payment status
- **AI size scanner** (see below), with a history of past scans
- Custom orders with reference image upload
- Chat with the seller, and product reviews
- Downloadable PDF receipt with a QR code (mPDF)

**For the admin**
- Dashboard, plus product, category, order, and custom-order management

## How the size scanner works

The scanner runs entirely in the browser (`assets/js/tryon.js`), so no image is sent to a server for inference.

1. The webcam feed goes to **MediaPipe Pose**, which returns 33 body landmarks per frame.
2. The scanner only measures when both shoulders and both hips are visible with confidence above 0.6. Otherwise it asks the user to step back.
3. **Pixel-to-cm scale:** the distance between the two ears is treated as an average face width (14.5 cm), which gives a cm-per-pixel ratio without a reference object.
4. From that scale it computes **shoulder width** and **torso length** (mid-shoulder to mid-hip), and estimates **chest circumference** as shoulder width × 2.4.
5. Each value is smoothed with a **30-frame moving average** to reduce jitter.
6. The estimated chest size is matched against a size chart for the selected school level, and the app recommends a size that is in stock.
7. The captured frame and measurements are saved to the user's scan history (`pelanggan/tryon_process.php`).

**Limitations.** Measurements are estimates. The face-width reference and the 2.4 chest ratio are population averages, so accuracy depends on the user's distance from the camera, posture, and body shape. It is meant to narrow the choice down, not to replace a tape measure.

## Tech stack

- **Backend:** PHP (native), MySQL
- **Frontend:** HTML, CSS, vanilla JavaScript
- **Computer vision:** MediaPipe Pose (in the browser)
- **Payments:** Midtrans Snap and webhook (`midtrans/midtrans-php`)
- **Documents:** mPDF and `mpdf/qrcode` for receipts
- **Dependencies:** Composer

## Project structure

```
index.php, katalog.php, produk_detail.php   Public pages
pelanggan/                                   Customer area: cart, checkout, payment, try-on, chat, custom orders
admin/                                       Admin dashboard and CRUD
assets/js/tryon.js                           Body scanner (MediaPipe Pose)
midtrans_webhook.php                         Payment notification handler
cetak_bukti.php                              PDF receipt
templates/                                   Shared header, navbar, footer
data/                                        Product seed data, SQL migration, hosting guide
```

## Running locally

1. Clone the repo and run `composer install`.
2. Create a MySQL database. The full schema is not included in this repo; `data/migrate_jenjang.sql` only contains a migration.
3. Create `koneksi.php` (see `koneksi_PRODUCTION.php` for the format) and `config/config.php` with your Midtrans keys. Both files are gitignored, so never commit real keys.
4. Serve the folder with PHP (for example MAMP or `php -S localhost:8000`) and open it in a browser. The webcam scanner needs `localhost` or HTTPS.

See `data/HOSTING_GUIDE.md` for deployment notes.

## Author

**Syahri Banun**, Artificial Intelligence Engineering, Institut Teknologi Sepuluh Nopember
[LinkedIn](https://www.linkedin.com/in/syahri-banun-b358b3262)

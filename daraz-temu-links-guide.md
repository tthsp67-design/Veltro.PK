# Veltro PK — Daraz & Temu Affiliate Setup & Search Console Guide

## 1. Included Files in This ZIP
- `index.html`: Complete Veltro PK storefront with PKR pricing, category filters, search, product review/pros-cons modal, user login (Google, Gmail/Email, +92 OTP), wishlist/saved deals, JSON-LD schema, and password-protected Admin Product Manager (SHA-256 hash for `h4ssan@19920#`).
- `assets/veltro-logo.svg`: Veltro PK vector logo used in the header and favicon.
- `robots.txt`: Search engine crawler rules referencing `/sitemap.xml`.
- `sitemap.xml`: XML sitemap ready for Google Search Console submission.
- `daraz-temu-links-guide.md`: This quick guide for adding real Daraz and Temu affiliate links.

## 2. How to Add Daraz & Temu Affiliate Links
1. Open your live site and click **🔒 Manage Products** in the footer.
2. Enter your admin password to unlock the Product Manager.
3. Click **Edit** on any sample product (or fill **Add New Product**):
   - **Store**: Enter `Daraz` or `Temu`.
   - **Affiliate URL**: Paste your tracking link from the **Daraz Affiliate Program** (e.g., `https://www.daraz.pk/...` with your affiliate tracking URL) or your **Temu Affiliate** link (with promo code `rfa751158`).
   - **Price (PKR)**: Enter the approximate price in Pakistani Rupees.
4. Click **Save Product**, then click **⬇ Download Updated index.html** and re-upload `index.html` to your hosting root folder so every visitor sees your updated products.

## 3. Submitting to Google Search Console
1. Upload all extracted files (`index.html`, `robots.txt`, `sitemap.xml`, and the `assets/` folder) to your live domain root (`public_html/` or hosting root).
2. Open **Google Search Console**, select or add your property (`https://your-domain/`), and verify ownership.
3. Go to **Sitemaps**, submit `sitemap.xml`, and use **URL Inspection** on your homepage URL to request indexing.

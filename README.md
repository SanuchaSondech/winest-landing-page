# WINEST Landing Page

เว็บไซต์หลักสำหรับค่าย VTuber WINEST (หน้าแรก, แนะนำค่าย, โปรไฟล์สมาชิก และหน้าบริการงานวาด/คอมมิชชัน)

ดูเว็บจริง: https://winest.vercel.app/

## Tech Stack

- Astro (`@astrojs/sitemap`)
- TypeScript, Vanilla CSS (CSS Variables), Vanilla JS
- JSON Static Data (`src/data/*.json`, `src/data/*.en.json`)
- Hosting Config: `netlify.toml` (Security Headers & Cache), `astro.config.mjs` (Vercel target)

## จุดประสงค์

โปรเจกต์แรกที่ทำให้ค่าย WINEST เพื่อฝึก UI Design, SEO, การจัดหน้า Responsive และจูนให้เลื่อนบนมือถือได้ลื่น โดยแยกข้อความกับชุดสีออกจากโค้ด HTML เพื่อให้สลับภาษาและเปลี่ยนธีมได้จากไฟล์ข้อมูล

## จุดเด่น

- ข้อความหน้าเว็บ, เมนู, ประวัติสมาชิก และราคาคอมมิชชันทั้งหมดดึงจากไฟล์ JSON ใน `src/data/*.json` (ภาษาไทย) และ `*.en.json` (ภาษาอังกฤษ) แล้วสร้างเป็น static route แยก `/` กับ `/en/*`
- คุมชุดสีด้วย CSS Variables ใน `src/styles/global.css` ตามสัดส่วน 60-30-10 และสูตรขอบโค้ง (`--radius-outer = --radius-inner + --space-card-inner`) สลับธีม Dark / Light ผ่าน `data-theme` บน `<html>` พร้อม inline script กันจอกระพริบก่อนโหลดเสร็จ
- จัดการ SEO ใน `src/layouts/Layout.astro` ครบทั้ง `canonical`, `hreflang` (`th`, `en`, `x-default`), Open Graph, Twitter Card, `robots.txt`, Sitemap อัตโนมัติ และ JSON-LD Schema (`Organization`, `WebSite`)
- จูนประสิทธิภาพสำหรับมือถือด้วย `clamp()`, `@media (max-width: 768px)`, `NavMobileDrawer.astro`, ภาพ `.webp` และโหลด Google Fonts แบบ non-blocking (`media="print"` แล้วสลับเป็น `all`)
- ระบบ Scroll Reveal (`src/scripts/scroll-reveal.js`) ใช้ `IntersectionObserver` แล้วสั่ง `unobserve` ทันทีหลังแสดงผลเพื่อคืนหน่วยความจำ รองรับ `prefers-reduced-motion` และใช้ `translate3d` บน GPU กับ `contain: strict` ใน `HamsterScrollSlider.astro` แทน scrollbar ปกติ

## โครงสร้างหลักใน `src/`

- `src/data/`: ไฟล์ JSON เก็บเนื้อหาไทย-อังกฤษ (`home`, `members`, `commissions`, `navigation`, `about`)
- `src/layouts/Layout.astro`: โครงหลักของทุกหน้า, SEO meta tags, JSON-LD และตัวจัดการธีม
- `src/pages/`: หน้าที่ build เป็น static HTML ทั้งภาษาไทย (`/`) และภาษาอังกฤษ (`/en/`)
- `src/components/`: ชิ้นส่วน UI แยกตามหมวด (`hero`, `about`, `members`, `arts`, `commissions`, `navigation`, `common`)
- `src/styles/`: ไฟล์ CSS แยกตามหน้า และ `global.css` สำหรับตัวแปรธีมกลาง
- `src/scripts/`: สคริปต์ฝั่ง client สำหรับ `members-carousel.js` และ `scroll-reveal.js`
# Wedding Web Application - Project Plan

> **Status**: Draft - Đang bàn bạc  
> **Author**: Senior Developer Review  
> **Created**: 2026-03-02  
> **Tech Stack**: Next.js 16 · React 19 · Tailwind CSS 4 · TypeScript

---

## 1. Tổng Quan & Đánh Giá Ý Tưởng

### 1.1. Ý tưởng gốc

| # | Feature | Mô tả |
|---|---------|-------|
| 1 | Thiệp cưới online | UI đẹp, bố cục, ảnh, hiệu ứng |
| 2 | Album ảnh cưới | Trình chiếu slideshow, hiệu ứng |
| 3 | Photobooth | Kết nối máy ảnh, chụp và xử lý |
| 4 | Chatbot | Knowledge về đám cưới, cho khách tra cứu |

### 1.2. Đánh giá & Bổ sung từ Senior Dev

**Điểm mạnh:**
- Đây là một product hoàn chỉnh, không chỉ là 1 landing page
- Kết hợp online (thiệp, chatbot) + offline (photobooth) → trải nghiệm xuyên suốt
- Có tính tái sử dụng: có thể mở rộng thành SaaS cho nhiều cặp đôi

**Điểm cần bổ sung:**

| # | Feature bổ sung | Lý do |
|---|----------------|-------|
| 5 | **RSVP / Xác nhận tham dự** | Khách RSVP online, quản lý số lượng khách, chọn bàn tiệc |
| 6 | **Guestbook / Sổ lưu bút** | Khách để lại lời chúc, có thể kèm ảnh/video ngắn |
| 7 | **QR Check-in** | Check-in bằng QR tại sảnh, biết ai đã đến |
| 8 | **Admin Dashboard** | Quản lý nội dung, khách mời, xem thống kê |
| 9 | **Timeline / Lịch trình** | Hiển thị lịch trình buổi lễ cho khách |
| 10 | **Gift Registry / Mừng cưới** | Chuyển khoản, danh sách quà mong muốn |

> 💡 **Gợi ý**: Feature 5-10 là "nice-to-have" nhưng tạo ra giá trị lớn. Nên ưu tiên RSVP (5) và Admin (8) vì chúng ảnh hưởng trực tiếp đến vận hành.

---

## 2. Kiến Trúc Hệ Thống

### 2.1. High-Level Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    FRONTEND (Next.js 16)                  │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ Thiệp    │  │ Album    │  │Photobooth│  │ Chatbot │ │
│  │ Cưới     │  │ Ảnh      │  │          │  │         │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │ RSVP     │  │Guestbook │  │ QR       │              │
│  │          │  │          │  │ Check-in │              │
│  └──────────┘  └──────────┘  └──────────┘              │
├──────────────────────────────────────────────────────────┤
│                    ADMIN PANEL                           │
│  Content Management · Guest List · Analytics · Settings  │
├──────────────────────────────────────────────────────────┤
│                    BACKEND (Next.js API Routes)          │
│  REST API · Server Actions · WebSocket (Photobooth)      │
├──────────────────────────────────────────────────────────┤
│                    DATABASE & SERVICES                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │
│  │ Supabase │  │Cloudinary│  │ OpenAI   │  │  Resend │ │
│  │ DB+Auth  │  │ Media    │  │ Chatbot  │  │  Email  │ │
│  └──────────┘  └──────────┘  └──────────┘  └─────────┘ │
└──────────────────────────────────────────────────────────┘
```

### 2.2. Tech Stack Chi Tiết

| Layer | Technology | Lý do chọn |
|-------|-----------|-------------|
| **Framework** | Next.js 16 (App Router) | SSR/SSG, Server Components, API Routes, đã setup |
| **UI** | React 19 + Tailwind CSS 4 | Đã setup, utility-first, nhanh |
| **Components** | shadcn/ui + Radix UI | Accessible, customizable, free |
| **Animation** | Framer Motion | Smooth page transitions, scroll animations |
| **Icons** | RemixIcon | 3100+ icons, đẹp, nhẹ |
| **Database** | Supabase (PostgreSQL) | Free tier tốt, Auth built-in, Realtime |
| **Media Storage** | Cloudinary / Supabase Storage | Optimize ảnh, transform, CDN |
| **AI Chatbot** | OpenAI GPT API / Vercel AI SDK | Streaming, context window tốt |
| **Email** | Resend | Free tier, đẹp, dễ dùng |
| **Camera API** | WebRTC (getUserMedia) | Browser native, không cần plugin |
| **QR Code** | qrcode + html5-qrcode | Generate + Scan |
| **Deployment** | Vercel | Free, tối ưu cho Next.js |
| **Font** | Google Fonts (Playfair Display + Lora) | Elegant serif cho wedding |

### 2.3. Folder Structure (Đề xuất)

```
wedding/
├── app/
│   ├── (guest)/                    # Guest-facing pages
│   │   ├── page.tsx                # Landing → Thiệp cưới
│   │   ├── album/page.tsx          # Album ảnh cưới
│   │   ├── rsvp/page.tsx           # Xác nhận tham dự
│   │   ├── guestbook/page.tsx      # Sổ lưu bút
│   │   ├── timeline/page.tsx       # Lịch trình
│   │   └── gift/page.tsx           # Mừng cưới
│   │
│   ├── (event)/                    # Tại sự kiện
│   │   ├── photobooth/page.tsx     # Photobooth
│   │   ├── checkin/page.tsx        # QR Check-in
│   │   └── chat/page.tsx           # Chatbot
│   │
│   ├── admin/                      # Admin panel
│   │   ├── layout.tsx
│   │   ├── page.tsx                # Dashboard
│   │   ├── guests/page.tsx         # Quản lý khách
│   │   ├── content/page.tsx        # Quản lý nội dung
│   │   ├── photos/page.tsx         # Quản lý ảnh
│   │   └── settings/page.tsx       # Cài đặt
│   │
│   ├── api/                        # API Routes
│   │   ├── chat/route.ts           # Chatbot API
│   │   ├── rsvp/route.ts           # RSVP API
│   │   ├── photos/route.ts         # Upload ảnh
│   │   ├── guestbook/route.ts      # Lưu bút
│   │   └── checkin/route.ts        # Check-in API
│   │
│   ├── layout.tsx                  # Root layout
│   ├── globals.css                 # Global styles
│   └── page.tsx                    # Redirect → thiệp
│
├── components/
│   ├── ui/                         # shadcn/ui components
│   ├── invitation/                 # Thiệp cưới components
│   │   ├── HeroSection.tsx
│   │   ├── CoupleIntro.tsx
│   │   ├── EventDetails.tsx
│   │   ├── CountdownTimer.tsx
│   │   ├── FloatingPetals.tsx      # Hiệu ứng cánh hoa
│   │   └── ParallaxSection.tsx
│   ├── album/                      # Album components
│   │   ├── PhotoGrid.tsx
│   │   ├── LightboxModal.tsx
│   │   ├── SlideShow.tsx
│   │   └── PhotoTransition.tsx
│   ├── photobooth/                 # Photobooth components
│   │   ├── CameraView.tsx
│   │   ├── CountdownOverlay.tsx
│   │   ├── FrameSelector.tsx
│   │   ├── PhotoPreview.tsx
│   │   └── PrintButton.tsx
│   ├── chat/                       # Chatbot components
│   │   ├── ChatWindow.tsx
│   │   ├── MessageBubble.tsx
│   │   └── QuickActions.tsx
│   └── shared/                     # Shared components
│       ├── Navigation.tsx
│       ├── Footer.tsx
│       ├── LoadingScreen.tsx
│       └── MusicPlayer.tsx         # Nhạc nền
│
├── lib/
│   ├── supabase.ts                 # Supabase client
│   ├── cloudinary.ts               # Cloudinary config
│   ├── ai.ts                       # AI/Chatbot config
│   └── utils.ts                    # Utilities
│
├── hooks/
│   ├── useCamera.ts                # WebRTC camera hook
│   ├── useCountdown.ts             # Countdown timer
│   ├── useScrollAnimation.ts       # Scroll-based animations
│   └── useMediaQuery.ts            # Responsive hook
│
├── types/
│   ├── guest.ts                    # Guest types
│   ├── photo.ts                    # Photo types
│   ├── rsvp.ts                     # RSVP types
│   └── wedding.ts                  # Wedding config types
│
├── data/
│   └── wedding-config.ts           # Thông tin đám cưới (static)
│
├── public/
│   ├── images/                     # Ảnh cưới
│   ├── frames/                     # Photobooth frames
│   ├── music/                      # Nhạc nền
│   └── fonts/                      # Custom fonts
│
└── PLAN.md                         # File này
```

---

## 3. Chi Tiết Từng Feature

### 3.1. 🎴 Thiệp Cưới Online (Feature 1)

**Mục tiêu**: Trang thiệp cưới digital đẹp, thay thế thiệp giấy

**Sections & Bố cục** (scroll dọc, single-page):

```
┌─────────────────────────────────────┐
│           HERO SECTION              │
│   Ảnh bìa full-width + tên cặp đôi │
│   Parallax scroll effect            │
│   Hiệu ứng cánh hoa rơi           │
│   Countdown timer                   │
├─────────────────────────────────────┤
│        COUPLE INTRODUCTION          │
│   ┌─────────┐     ┌─────────┐      │
│   │ Chú rể  │     │ Cô dâu  │      │
│   │  Avatar  │  &  │  Avatar  │      │
│   │  Bio     │     │  Bio     │      │
│   └─────────┘     └─────────┘      │
│   Love story timeline               │
├─────────────────────────────────────┤
│        EVENT DETAILS                │
│   📍 Lễ vu quy: Địa điểm, giờ     │
│   📍 Lễ thành hôn: Địa điểm, giờ  │
│   📍 Tiệc: Địa điểm, giờ         │
│   Embedded Google Maps              │
├─────────────────────────────────────┤
│        SAVE THE DATE                │
│   Calendar invite button            │
│   Countdown: XX ngày XX giờ XX phút│
├─────────────────────────────────────┤
│        QUAN VIÊN HAI HỌ            │
│   Bố mẹ cô dâu · Bố mẹ chú rể   │
│   Đại diện hai họ                  │
├─────────────────────────────────────┤
│        RSVP FORM                    │
│   Tên · SĐT · Số người · Bàn tiệc │
│   Dietary preferences              │
├─────────────────────────────────────┤
│        GUESTBOOK PREVIEW            │
│   Lời chúc từ khách đã gửi        │
├─────────────────────────────────────┤
│        FOOTER                       │
│   Thông tin chuyển khoản            │
│   QR thanh toán · Hashtag đám cưới │
└─────────────────────────────────────┘
```

**Hiệu ứng chính:**
- **Parallax scrolling**: Ảnh bìa di chuyển chậm khi scroll
- **Floating petals**: Cánh hoa hồng rơi nhẹ nhàng (CSS animation hoặc Canvas)
- **Scroll reveal**: Mỗi section fade-in khi scroll đến (Framer Motion `whileInView`)
- **Countdown timer**: Đếm ngược realtime đến ngày cưới
- **Particle effect**: Ánh sáng lấp lánh nhẹ ở background
- **Music player**: Nhạc nền (auto-play with user consent)

**Responsive**: Mobile-first (80%+ khách sẽ xem trên điện thoại)

---

### 3.2. 📸 Album Ảnh Cưới (Feature 2)

**Mục tiêu**: Trình chiếu ảnh cưới đẹp, có thể xem slideshow hoặc grid

**2 chế độ xem:**

#### Chế độ Gallery Grid
```
┌─────────────────────────────────┐
│  Masonry Grid Layout            │
│  ┌──────┐ ┌────────────┐       │
│  │      │ │            │       │
│  │ Ảnh 1│ │   Ảnh 2    │       │
│  │      │ │            │       │
│  ├──────┤ ├────────────┤       │
│  │      │ │    │       │       │
│  │ Ảnh 3│ │Ảnh4│ Ảnh 5 │       │
│  │      │ │    │       │       │
│  └──────┘ └────────────┘       │
│                                 │
│  Click ảnh → Lightbox fullscreen│
└─────────────────────────────────┘
```

#### Chế độ Slideshow
```
┌─────────────────────────────────┐
│                                 │
│    ← Prev    [Ảnh lớn]   Next →│
│                                 │
│    Transition effects:          │
│    • Fade                       │
│    • Slide                      │
│    • Ken Burns (zoom chậm)      │
│    • Crossfade                  │
│                                 │
│    ○ ○ ● ○ ○  (dots indicator)  │
│    Auto-play toggle             │
│    Nhạc nền đồng bộ            │
└─────────────────────────────────┘
```

**Hiệu ứng:**
- **Masonry layout**: Pinterest-style grid, responsive
- **Lightbox**: Click ảnh mở fullscreen với gesture (swipe, pinch-zoom trên mobile)
- **Ken Burns effect**: Zoom chậm vào ảnh trong slideshow
- **Lazy loading**: Next.js `<Image>` component, load ảnh khi cần
- **Category filter**: Pre-wedding · Lễ cưới · Tiệc · Honeymoon

---

### 3.3. 📷 Photobooth (Feature 3)

**Mục tiêu**: Khách tự chụp ảnh tại sự kiện, chọn frame, lưu/in

**Flow:**

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│  Chọn Frame │ ──→ │  Camera View │ ──→ │   Countdown  │
│  (6 mẫu)    │     │  Live preview│     │   3.. 2.. 1  │
└─────────────┘     └──────────────┘     └──────┬───────┘
                                                 │
                    ┌──────────────┐     ┌───────▼───────┐
                    │   Actions    │ ←── │  Photo Review │
                    │ • Chụp lại  │     │  Với frame    │
                    │ • Download   │     │  Filter nhẹ   │
                    │ • Chia sẻ   │     │               │
                    │ • In        │     └───────────────┘
                    └──────────────┘
```

**Technical Details:**

| Aspect | Solution |
|--------|----------|
| Camera access | WebRTC `navigator.mediaDevices.getUserMedia()` |
| Chụp ảnh | Canvas API: vẽ video frame lên canvas |
| Frame overlay | Canvas compositing: vẽ frame PNG lên ảnh |
| Filter | CSS filters hoặc Canvas pixel manipulation |
| Download | Canvas → `toBlob()` → download link |
| In ảnh | Kết nối máy in qua `window.print()` hoặc print server |
| DSLR camera | **Phương án 1**: gPhoto2 + WebSocket server (Linux/Mac) |
| | **Phương án 2**: Canon CCAPI / Sony Remote API (WiFi) |
| | **Phương án 3**: Dùng webcam/phone camera (đơn giản nhất) |

**Lưu ý về kết nối DSLR:**
> Kết nối DSLR trực tiếp từ browser **không khả thi** vì browser không có USB access.
> Cần một **local server** (Node.js/Python) chạy trên máy tính kết nối DSLR → giao tiếp qua WebSocket/HTTP với frontend.
>
> **Khuyến nghị Phase 1**: Dùng webcam/phone camera trước (WebRTC native).
> **Phase 2**: Tích hợp DSLR nếu cần chất lượng cao.

**Frame designs:**
- 3-4 mẫu frame PNG transparent
- Có tên cặp đôi + ngày cưới
- Tone phù hợp wedding theme
- Kích thước: 4x6 inches (standard photo print)

---

### 3.4. 🤖 Chatbot (Feature 4)

**Mục tiêu**: Khách hỏi bất kỳ thông tin gì về đám cưới

**Knowledge Base:**

```typescript
// data/wedding-config.ts
const weddingKnowledge = {
  couple: {
    groom: { name, bio, hobbies, job },
    bride: { name, bio, hobbies, job },
    loveStory: "...",
    howWeMet: "...",
  },
  events: [
    { name: "Lễ vu quy", time, location, address, mapUrl, dressCode },
    { name: "Lễ thành hôn", time, location, address, mapUrl },
    { name: "Tiệc cưới", time, location, address, mapUrl },
  ],
  families: {
    groomFamily: [{ name, relation, role }],
    brideFamily: [{ name, relation, role }],
  },
  logistics: {
    parking: "...",
    accommodation: ["Hotel A", "Hotel B"],
    transportation: "...",
    wifi: { ssid, password },
  },
  faq: [
    { q: "Dress code là gì?", a: "..." },
    { q: "Có chỗ đậu xe không?", a: "..." },
    { q: "Mừng cưới bao nhiêu?", a: "..." },
  ],
};
```

**UI:**
```
┌─────────────────────────────┐
│  💒 Wedding Assistant       │
│  ─────────────────────────  │
│                             │
│  🤖 Xin chào! Tôi là trợ lý│
│     đám cưới của A & B.     │
│     Hỏi tôi bất cứ điều gì!│
│                             │
│        [Lễ cưới ở đâu?] 👤 │
│                             │
│  🤖 Lễ thành hôn diễn ra   │
│     tại Gem Center, Q5...   │
│     📍 Xem bản đồ          │
│                             │
│  ── Quick Actions ────────  │
│  [📍 Địa điểm] [⏰ Giờ]   │
│  [👗 Dress code] [🅿️ Đậu xe]│
│                             │
│  ┌───────────────────┐ [➤] │
│  │ Nhập câu hỏi...   │     │
│  └───────────────────┘      │
└─────────────────────────────┘
```

**Implementation:**
- **Option A - AI (Recommended)**: Vercel AI SDK + OpenAI GPT-4o-mini
  - System prompt chứa toàn bộ wedding knowledge
  - Streaming response cho UX mượt
  - Chi phí thấp (~$0.15/1M input tokens)
  - Trả lời tự nhiên, linh hoạt

- **Option B - Rule-based**: Pattern matching + FAQ lookup
  - Không tốn phí API
  - Giới hạn khả năng hiểu
  - Cần define nhiều patterns

> **Khuyến nghị**: Option A với GPT-4o-mini. Chi phí cho ~200 khách hỏi vài câu = dưới $1.

---

## 4. Design System

### 4.1. Color Palette

```
Wedding Color Palette
─────────────────────────────────────────────

PRIMARY (Blush Pink - Hồng phấn)
  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
  │ #FFF0F3│ │ #FFB3C6│ │ #FF7EB3│ │ #E05297│
  │ 50     │ │ 200    │ │ 400    │ │ 600    │
  └────────┘ └────────┘ └────────┘ └────────┘

SECONDARY (Sage Green - Xanh lá nhạt)
  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
  │ #F0F7F0│ │ #B5D5B5│ │ #7FB37F│ │ #4A8C4A│
  │ 50     │ │ 200    │ │ 400    │ │ 600    │
  └────────┘ └────────┘ └────────┘ └────────┘

ACCENT (Gold - Vàng gold)
  ┌────────┐ ┌────────┐ ┌────────┐
  │ #FFF8E7│ │ #D4A574│ │ #B8860B│
  │ 50     │ │ 300    │ │ 500    │
  └────────┘ └────────┘ └────────┘

NEUTRAL (Warm White)
  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
  │ #FFFBF5│ │ #FAF5EF│ │ #8B7E74│ │ #2C2420│
  │ bg     │ │ card   │ │ muted  │ │ text   │
  └────────┘ └────────┘ └────────┘ └────────┘

RED ACCENT (Đỏ - cho điểm nhấn truyền thống)
  ┌────────┐ ┌────────┐
  │ #DC2626│ │ #991B1B│
  │ 600    │ │ 800    │
  └────────┘ └────────┘
```

**Nguyên tắc phối màu:**
- Background: Warm white (#FFFBF5) → tạo cảm giác ấm áp
- Primary action: Blush pink → nút CTA, links
- Secondary: Sage green → decorative elements, dividers
- Accent: Gold → borders, icons, tiêu đề quan trọng
- Red: Dùng ít, cho chi tiết truyền thống Việt Nam (song hỷ 囍, phong bao)

### 4.2. Typography

```
DISPLAY FONT (Tiêu đề lớn, tên cặp đôi):
  → Playfair Display (Serif, sang trọng)
  → Hoặc: Cormorant Garamond / Bodoni Moda

BODY FONT (Nội dung):
  → Lora (Serif, dễ đọc, thanh lịch)
  → Hoặc: Source Serif 4 / EB Garamond

ACCENT FONT (Chữ viết tay, decorative):
  → Great Vibes / Dancing Script / Parisienne
  → Dùng cho: "Save the Date", "&", tên lãng mạn

VIETNAMESE SUPPORT: Tất cả font trên đều hỗ trợ tiếng Việt ✓
```

### 4.3. Visual Elements

- **Decorative borders**: Ornamental frames, floral corners
- **Dividers**: Floral divider SVGs giữa các sections
- **Icons**: Đồng nhất style (line hoặc duotone)
- **Patterns**: Subtle floral watermark ở background
- **Song Hỷ (囍)**: Element Việt Nam truyền thống, cách điệu hiện đại
- **Textures**: Linen/paper texture nhẹ cho background

### 4.4. Animation Guidelines

| Element | Animation | Timing |
|---------|-----------|--------|
| Section appear | Fade up + scale | 0.6s ease-out, stagger 0.1s |
| Cánh hoa rơi | Float down + rotate | Continuous, random delay |
| Countdown | Flip animation | 1s per digit change |
| Photos | Scale up on hover | 0.3s ease |
| Page transitions | Fade + slide | 0.4s ease-in-out |
| Text reveal | Letter-by-letter | 0.05s per char |
| Parallax | translateY on scroll | Continuous, GPU-accelerated |

---

## 5. Database Schema (Supabase)

```sql
-- Cặp đôi
CREATE TABLE weddings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  groom_name TEXT NOT NULL,
  bride_name TEXT NOT NULL,
  wedding_date TIMESTAMPTZ NOT NULL,
  venue_name TEXT,
  venue_address TEXT,
  venue_map_url TEXT,
  story TEXT,
  theme_config JSONB,  -- colors, fonts, etc.
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Khách mời
CREATE TABLE guests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  wedding_id UUID REFERENCES weddings(id),
  name TEXT NOT NULL,
  phone TEXT,
  email TEXT,
  group_name TEXT,          -- "Nhà trai", "Nhà gái", "Bạn bè"
  table_number INT,
  num_attendees INT DEFAULT 1,
  rsvp_status TEXT DEFAULT 'pending',  -- pending, confirmed, declined
  dietary_notes TEXT,
  checked_in BOOLEAN DEFAULT false,
  checked_in_at TIMESTAMPTZ,
  qr_code TEXT UNIQUE,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Ảnh
CREATE TABLE photos (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  wedding_id UUID REFERENCES weddings(id),
  url TEXT NOT NULL,
  thumbnail_url TEXT,
  category TEXT,            -- 'prewedding', 'ceremony', 'reception', 'photobooth'
  caption TEXT,
  sort_order INT,
  is_featured BOOLEAN DEFAULT false,
  taken_by TEXT,            -- 'photographer', 'photobooth', 'guest'
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Lời chúc (Guestbook)
CREATE TABLE wishes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  wedding_id UUID REFERENCES weddings(id),
  guest_name TEXT NOT NULL,
  message TEXT NOT NULL,
  photo_url TEXT,           -- ảnh kèm theo (optional)
  is_approved BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Chat messages (for analytics)
CREATE TABLE chat_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  wedding_id UUID REFERENCES weddings(id),
  role TEXT NOT NULL,       -- 'user', 'assistant'
  content TEXT NOT NULL,
  session_id TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Quan viên hai họ
CREATE TABLE family_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  wedding_id UUID REFERENCES weddings(id),
  name TEXT NOT NULL,
  relation TEXT NOT NULL,   -- 'Bố chú rể', 'Mẹ cô dâu'...
  side TEXT NOT NULL,       -- 'groom', 'bride'
  role TEXT,                -- 'Chủ hôn', 'MC'...
  sort_order INT,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

---

## 6. Phân Chia Phase

### Phase 1 - MVP (2-3 tuần) ⭐ Ưu tiên
> **Mục tiêu**: Thiệp cưới online hoàn chỉnh, đủ dùng

| Task | Ưu tiên | Est. |
|------|---------|------|
| Setup project: fonts, colors, shadcn/ui, Framer Motion | Cao | 1 ngày |
| Thiệp cưới: Hero + Couple intro + Event details | Cao | 2-3 ngày |
| Thiệp cưới: Countdown + Quan viên + Footer | Cao | 1-2 ngày |
| Hiệu ứng: Parallax, scroll reveal, cánh hoa rơi | Cao | 1-2 ngày |
| RSVP form (basic) | Cao | 1 ngày |
| Supabase setup + RSVP API | Cao | 1 ngày |
| Mobile responsive + testing | Cao | 1-2 ngày |
| Deploy lên Vercel | Cao | 0.5 ngày |

**Deliverable**: Link thiệp cưới online gửi được cho khách

---

### Phase 2 - Album & Guestbook (1-2 tuần)

| Task | Ưu tiên | Est. |
|------|---------|------|
| Album: Masonry grid + Lightbox | Cao | 2 ngày |
| Album: Slideshow mode + Ken Burns | TB | 1-2 ngày |
| Album: Category filter + lazy load | TB | 1 ngày |
| Guestbook: Form submit + display | Cao | 1 ngày |
| Guestbook: API + moderation | TB | 0.5 ngày |
| Music player component | Thấp | 0.5 ngày |

**Deliverable**: Album ảnh cưới đẹp + sổ lưu bút

---

### Phase 3 - Chatbot (1 tuần)

| Task | Ưu tiên | Est. |
|------|---------|------|
| Chatbot UI: Chat window, bubbles, quick actions | Cao | 1-2 ngày |
| Chatbot: Vercel AI SDK + OpenAI integration | Cao | 1 ngày |
| Chatbot: Knowledge base + system prompt | Cao | 0.5 ngày |
| Chatbot: Streaming response + UX polish | TB | 1 ngày |
| Floating chat button trên mọi trang | TB | 0.5 ngày |

**Deliverable**: Chatbot hoạt động, trả lời thông tin đám cưới

---

### Phase 4 - Photobooth & Check-in (2 tuần)

| Task | Ưu tiên | Est. |
|------|---------|------|
| Photobooth: Camera access (WebRTC) | Cao | 1-2 ngày |
| Photobooth: Capture + Canvas processing | Cao | 1-2 ngày |
| Photobooth: Frame overlay + filters | TB | 1-2 ngày |
| Photobooth: Download + share + upload | TB | 1 ngày |
| Photobooth: Print integration (basic) | Thấp | 1 ngày |
| QR Check-in: Generate QR cho khách | TB | 1 ngày |
| QR Check-in: Scan + mark attendance | TB | 1 ngày |

**Deliverable**: Photobooth hoạt động tại sự kiện + QR check-in

---

### Phase 5 - Admin & Polish (1-2 tuần)

| Task | Ưu tiên | Est. |
|------|---------|------|
| Admin: Auth (Supabase Auth) | Cao | 0.5 ngày |
| Admin: Dashboard overview | Cao | 1 ngày |
| Admin: Guest management CRUD | Cao | 1-2 ngày |
| Admin: Photo management + upload | TB | 1 ngày |
| Admin: Content editing | TB | 1 ngày |
| Admin: Wedding config settings | TB | 1 ngày |
| Final polish: animations, edge cases | Cao | 1-2 ngày |
| Performance optimization + Lighthouse | TB | 1 ngày |

**Deliverable**: Admin panel quản lý mọi thứ

---

## 7. Các Quyết Định Cần Thảo Luận

### 7.1. Scope & Priority

| Câu hỏi | Options |
|----------|---------|
| Có cần account system cho khách không? | A) Không, mở cho ai cũng xem · B) Có, yêu cầu nhập SĐT/tên |
| Multi-language? | A) Chỉ tiếng Việt · B) Việt + Anh |
| Một đám cưới hay multi-tenant? | A) Chỉ cho 1 đám cưới (đơn giản) · B) Platform cho nhiều cặp đôi (phức tạp) |
| Nhạc nền? | A) Có, auto-play with consent · B) Không |
| Photobooth camera source? | A) Webcam/điện thoại (đơn giản) · B) DSLR (phức tạp, cần server riêng) |

### 7.2. Technical Decisions

| Câu hỏi | Options |
|----------|---------|
| Database | A) Supabase (PostgreSQL + Auth + Realtime, free tier) · B) Firebase · C) PlanetScale |
| Image hosting | A) Supabase Storage · B) Cloudinary (auto-optimize) · C) Uploadthing |
| AI Chatbot provider | A) OpenAI GPT-4o-mini · B) Google Gemini · C) Anthropic Claude |
| Animation library | A) Framer Motion (popular, React-focused) · B) GSAP (powerful, complex) · C) CSS only |
| State management | A) React Context/hooks only · B) Zustand (nếu phức tạp) |

### 7.3. Design Decisions

| Câu hỏi | Options |
|----------|---------|
| Phong cách chủ đạo? | A) Hiện đại tối giản (minimalist elegant) · B) Truyền thống Việt Nam (sắc đỏ vàng) · C) Luxury (gold + dark) · D) Rustic (vintage, linen textures) |
| Color tone? | A) Blush pink + Sage green + Gold (đã đề xuất) · B) Red + Gold (truyền thống) · C) White + Navy + Gold · D) Khác |
| Thiệp format? | A) Single-page scroll (mobile-friendly) · B) Multi-page flipbook style · C) Horizontal scroll story |

---

## 8. Rủi Ro & Giải Pháp

| Rủi ro | Impact | Giải pháp |
|--------|--------|-----------|
| Ảnh nặng, load chậm | Cao | Next.js Image optimization, Cloudinary transform, lazy load, WebP format |
| Camera không hoạt động trên một số browser | TB | Feature detection, fallback upload, test nhiều thiết bị |
| Chatbot trả lời sai | TB | System prompt chặt chẽ, giới hạn scope, test nhiều câu hỏi |
| Chi phí OpenAI vượt budget | Thấp | GPT-4o-mini rất rẻ, rate limit per session, cache responses |
| Supabase free tier hết quota | Thấp | 500MB DB + 1GB storage đủ cho 1 đám cưới |
| Mobile performance | Cao | Giảm animation trên mobile, giảm particle count, test on real devices |
| WiFi tại sự kiện kém | Cao | Photobooth: local processing trước, upload sau. PWA offline support |

---

## 9. Ước Tính Tổng

| Metric | Value |
|--------|-------|
| **Tổng thời gian ước tính** | 7-10 tuần (part-time) hoặc 4-5 tuần (full-time) |
| **Chi phí hosting** | $0 (Vercel free + Supabase free) |
| **Chi phí AI** | ~$1-5/tháng (GPT-4o-mini) |
| **Chi phí domain** | ~$10-15/năm (optional) |
| **Tổng chi phí** | ~$15-20 cho toàn bộ đám cưới |

---

## 10. Next Steps

Sau khi thống nhất plan này, thứ tự thực hiện:

1. **Confirm decisions** ở mục 7 (scope, design, tech choices)
2. **Setup project base** (fonts, colors, design tokens, shadcn/ui)
3. **Bắt đầu Phase 1** - Thiệp cưới online

---

> *Plan này là bản draft để thảo luận. Mọi chi tiết đều có thể thay đổi theo ý kiến của bạn.*

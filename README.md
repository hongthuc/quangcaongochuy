<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
  <title>Quảng Cáo Ngọc Huy - Thi Công Bảng Hiệu, Chữ Nổi, Hộp Đèn Đà Nẵng | quangcaongochuy.com</title>
  <meta name="description" content="Công Ty TNHH In - Quảng Cáo Ngọc Huy (quangcaongochuy.com) chuyên thiết kế, thi công bảng hiệu quảng cáo, chữ nổi Mica, Inox, Alu, hộp đèn LED, mặt dựng Alu tại 27 Chu Huy Mân, Hiệp Đức, TP. Đà Nẵng. Hotline: 0909.017.003.">

  <!-- Meta Open Graph & Thumbnail khi chia sẻ link trang web (lấy từ logo chính thức) -->
  <meta property="og:type" content="website">
  <meta property="og:site_name" content="Quảng Cáo Ngọc Huy">
  <meta property="og:url" content="https://quangcaongochuy.com/">
  <meta property="og:title" content="Quảng Cáo Ngọc Huy - Chuyên Thiết Kế & Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng">
  <meta property="og:description" content="Thi công bảng hiệu chữ nổi Mica, Inox, Alu, Hộp đèn, LED ma trận, Neon Sign, Mặt dựng Alu trọn gói giá xưởng. Địa chỉ: 27 Chu Huy Mân, Hiệp Đức, TP. Đà Nẵng. Hotline: 0909.017.003.">
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1P6acExoU2Gj-0bEF5zsAifsEsKGRdptN&sz=w1200">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1P6acExoU2Gj-0bEF5zsAifsEsKGRdptN&sz=w1200">
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1P6acExoU2Gj-0bEF5zsAifsEsKGRdptN&sz=w256">

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              navy: '#0B2C5D',      // Xanh dương đậm chủ đạo theo bộ nhận diện ngành in - quảng cáo
              navyDark: '#071D3F',  // Xanh đậm cho nền banner & footer
              blue: '#164E9B',      // Xanh trung tính hover
              red: '#D92027',       // Đỏ thương hiệu cho nút CTA & % giảm giá Flatsome
              redDark: '#B3161C',
              gold: '#F59E0B',      // Vàng điểm nhấn cao cấp
              light: '#F5F7FA',     // Nền sáng sạch kiểu Flatsome
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Khóa tràn viền tuyệt đối và chống lệch phải trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100vw;
      overflow-x: hidden;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: #FFFFFF;
      color: #1E293B;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% màn hình, căn giữa cân đối */
    .nh-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }
    @media (min-width: 768px) {
      .nh-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Kích thước chuẩn của 2 Banner tự trượt:
       - Điện thoại: tỷ lệ 300 x 250 px
       - Máy tính: tỷ lệ 1920 x 1000 px */
    .hero-banner-box {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
      background-color: #071D3F;
    }
    @media (min-width: 768px) {
      .hero-banner-box {
        aspect-ratio: 1920 / 1000;
      }
    }

    /* Hiệu ứng chuyển slide mượt mà */
    .banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }
    .banner-slide {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
    }

    /* Tiêu đề section chuẩn Flatsome đơn giản, dễ dựng lại trên UXBuilder */
    .flatsome-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E2E8F0;
      padding-bottom: 8px;
      margin-bottom: 18px;
    }
    .flatsome-section-title h2 {
      position: relative;
      display: inline-block;
      margin: 0;
    }
    .flatsome-section-title h2::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: #0B2C5D;
    }

    /* Card sản phẩm chuẩn Flatsome */
    .flatsome-card {
      transition: box-shadow 0.25s ease, transform 0.25s ease;
    }
    .flatsome-card:hover {
      box-shadow: 0 8px 24px rgba(11, 44, 93, 0.10);
      transform: translateY(-2px);
    }
    .flatsome-card img {
      transition: transform 0.45s ease;
    }
    .flatsome-card:hover img {
      transform: scale(1.04);
    }

    /* Menu dropdown trên máy tính */
    .nav-dropdown-parent:hover .nav-dropdown-panel {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }
    .nav-dropdown-panel {
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
    }

    /* Ẩn thanh cuộn phụ cho thanh lọc ngang trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng sóng nhẹ cho cụm nút liên hệ nổi */
    @keyframes pulseRing {
      0% { transform: scale(0.95); opacity: 0.7; }
      70% { transform: scale(1.3); opacity: 0; }
      100% { transform: scale(1.3); opacity: 0; }
    }
    .contact-pulse::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background: inherit;
      z-index: -1;
      animation: pulseRing 2s infinite;
    }
  </style>
</head>

<body class="bg-white text-slate-800 antialiased">

  <!-- ==================== HEADER (2 HÀNG CHUẨN FLATSOME) ==================== -->
  <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (KHÔNG để nút Gọi ngay tránh tràn viền) -->
  <!-- Hàng dưới: Danh mục trang web 1 hàng gọn đẹp không xuống dòng chữ -->
  <header id="site-header" class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">
    <!-- HÀNG TRÊN -->
    <div class="nh-container py-2.5 md:py-3">
      <div class="flex items-center justify-between gap-2 md:gap-6">
        <!-- Nút mở menu mobile -->
        <button type="button" id="mobile-menu-open" aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-50 shrink-0">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
          </svg>
        </button>

        <!-- Logo gọn nhỏ -->
        <a href="#trang-chu" class="flex items-center gap-2.5 shrink-0 min-w-0">
          <img
            src="https://drive.google.com/thumbnail?id=1P6acExoU2Gj-0bEF5zsAifsEsKGRdptN&sz=w400"
            alt="Logo Quảng Cáo Ngọc Huy"
            referrerpolicy="no-referrer"
            onerror="handleImgError(this, '1P6acExoU2Gj-0bEF5zsAifsEsKGRdptN', 'NGOC HUY')"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[125px] sm:max-w-[155px] object-contain rounded"
          >
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-sm md:text-[15px] font-extrabold tracking-tight text-brand-navy uppercase">QUẢNG CÁO NGỌC HUY</span>
            <span class="text-[11px] text-slate-500 font-medium">quangcaongochuy.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm (Desktop & Tablet) -->
        <div class="hidden md:flex flex-1 max-w-xl relative">
          <form id="desktop-search-form" class="w-full flex items-center">
            <input
              type="text"
              id="desktop-search-input"
              placeholder="Tìm bảng hiệu, chữ nổi Mica, Inox, hộp đèn, mặt dựng Alu..."
              class="w-full h-10 pl-4 pr-11 text-[13px] bg-slate-50 border border-slate-300 rounded-l-lg focus:outline-none focus:border-brand-navy focus:bg-white transition"
              autocomplete="off"
            >
            <button type="submit" aria-label="Tìm kiếm"
              class="h-10 px-4 bg-brand-navy hover:bg-brand-blue text-white rounded-r-lg transition flex items-center justify-center shrink-0">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
              </svg>
            </button>
          </form>
          <!-- Kết quả gợi ý tìm kiếm nhanh -->
          <div id="search-results-dropdown" class="hidden absolute top-full left-0 right-0 mt-1 bg-white border border-slate-200 rounded-lg shadow-xl z-50 max-h-80 overflow-y-auto"></div>
        </div>

        <!-- Cụm nút bên phải: Nút tìm kiếm (Mobile) + Giỏ hàng -->
        <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
          <!-- Nút mở thanh tìm kiếm trên Mobile -->
          <button type="button" id="mobile-search-toggle" aria-label="Tìm kiếm"
            class="md:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-slate-200 text-slate-700 hover:bg-slate-50">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z"/>
            </svg>
          </button>

          <!-- Giỏ hàng chuẩn Flatsome -->
          <button type="button" id="cart-open-btn"
            class="flex items-center gap-2 h-10 px-3 sm:px-3.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-brand-navy hover:text-white hover:border-brand-navy text-brand-navy transition group">
            <div class="relative">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"/>
              </svg>
              <span id="cart-badge"
                class="absolute -top-2 -right-2 min-w-[18px] h-[18px] px-1 rounded-full bg-brand-red text-white text-[10px] font-bold flex items-center justify-center">0</span>
            </div>
            <span class="hidden sm:inline text-[12.5px] font-semibold whitespace-nowrap">Giỏ hàng</span>
          </button>
        </div>
      </div>

      <!-- Thanh tìm kiếm sổ xuống trên Mobile -->
      <div id="mobile-search-bar" class="hidden md:hidden mt-2.5 pt-2.5 border-t border-slate-100">
        <form id="mobile-search-form" class="flex items-center w-full">
          <input
            type="text"
            id="mobile-search-input"
            placeholder="Tìm sản phẩm, loại bảng hiệu..."
            class="w-full h-9 pl-3 pr-3 text-[13px] bg-slate-50 border border-slate-300 rounded-l-lg focus:outline-none focus:border-brand-navy"
          >
          <button type="submit" class="h-9 px-3.5 bg-brand-navy text-white text-xs font-semibold rounded-r-lg shrink-0">
            Tìm
          </button>
        </form>
      </div>
    </div>

    <!-- HÀNG DƯỚI: THANH DANH MỤC CHÍNH TRÊN MÁY TÍNH (1 HÀNG GỌN ĐẸP, KHÔNG XUỐNG DÒNG TÊN DANH MỤC) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block w-full bg-brand-navy text-white border-t border-brand-navyDark">
      <div class="nh-container">
        <ul class="flex items-center justify-center flex-wrap gap-x-1 xl:gap-x-3 py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu"
              class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-blue transition">
              TRANG CHỦ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu"
              class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-blue transition">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Menu có Mega Dropdown cho DỊCH VỤ / LOẠI BẢNG HIỆU -->
          <li class="shrink-0 relative nav-dropdown-parent">
            <a href="#dich-vu"
              class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-blue transition">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
              </svg>
            </a>
            <!-- Mega Dropdown gọn gàng -->
            <div class="nav-dropdown-panel absolute left-1/2 -translate-x-1/2 top-full w-[860px] max-w-[94vw] bg-white text-slate-800 rounded-b-xl shadow-2xl border border-slate-200 p-5 z-50">
              <div class="grid grid-cols-3 gap-5 text-left">
                <div>
                  <a href="#cat-chu-noi" onclick="selectCategoryFilter('chu-noi')" class="block text-[12.5px] font-bold text-brand-navy uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-red">
                    Bảng hiệu chữ nổi
                  </a>
                  <ul class="space-y-1.5 text-[12.5px] text-slate-600">
                    <li><a href="#cat-chu-noi" onclick="selectCategoryFilter('chu-noi')" class="hover:text-brand-red transition">• Chữ nổi Mica (có đèn / không đèn)</a></li>
                    <li><a href="#cat-chu-noi" onclick="selectCategoryFilter('chu-noi')" class="hover:text-brand-red transition">• Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                    <li><a href="#cat-chu-noi" onclick="selectCategoryFilter('chu-noi')" class="hover:text-brand-red transition">• Chữ nổi Tôn sơn tĩnh điện</a></li>
                    <li><a href="#cat-chu-noi" onclick="selectCategoryFilter('chu-noi')" class="hover:text-brand-red transition">• Chữ nổi Alu</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#cat-hop-den" onclick="selectCategoryFilter('hop-den')" class="block text-[12.5px] font-bold text-brand-navy uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-red">
                    Bảng hiệu hộp đèn
                  </a>
                  <ul class="space-y-1.5 text-[12.5px] text-slate-600">
                    <li><a href="#cat-hop-den" onclick="selectCategoryFilter('hop-den')" class="hover:text-brand-red transition">• Hộp đèn bạt Hiflex / bạt 3M</a></li>
                    <li><a href="#cat-hop-den" onclick="selectCategoryFilter('hop-den')" class="hover:text-brand-red transition">• Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                    <li><a href="#cat-hop-den" onclick="selectCategoryFilter('hop-den')" class="hover:text-brand-red transition">• Hộp đèn siêu mỏng (tranh điện)</a></li>
                    <li><a href="#cat-hop-den" onclick="selectCategoryFilter('hop-den')" class="hover:text-brand-red transition">• Hộp đèn LED vẫy</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#cat-den-led" onclick="selectCategoryFilter('den-led')" class="block text-[12.5px] font-bold text-brand-navy uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-red">
                    Bảng hiệu đèn LED & Điện tử
                  </a>
                  <ul class="space-y-1.5 text-[12.5px] text-slate-600">
                    <li><a href="#cat-den-led" onclick="selectCategoryFilter('den-led')" class="hover:text-brand-red transition">• Bảng hiệu LED ma trận (chạy chữ)</a></li>
                    <li><a href="#cat-den-led" onclick="selectCategoryFilter('den-led')" class="hover:text-brand-red transition">• Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                    <li><a href="#cat-den-led" onclick="selectCategoryFilter('den-led')" class="hover:text-brand-red transition">• Màn hình LED quảng cáo</a></li>
                  </ul>
                </div>

                <div>
                  <a href="#cat-mat-dung" onclick="selectCategoryFilter('mat-dung')" class="block text-[12.5px] font-bold text-brand-navy uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-red">
                    Mặt dựng & Trang trí nội ngoại thất
                  </a>
                  <ul class="space-y-1.5 text-[12.5px] text-slate-600">
                    <li><a href="#cat-mat-dung" onclick="selectCategoryFilter('mat-dung')" class="hover:text-brand-red transition">• Ốp mặt dựng Alu (Aluminium)</a></li>
                    <li><a href="#cat-mat-dung" onclick="selectCategoryFilter('mat-dung')" class="hover:text-brand-red transition">• Vách ngăn CNC / Cắt khắc Laser</a></li>
                    <li><a href="#cat-mat-dung" onclick="selectCategoryFilter('mat-dung')" class="hover:text-brand-red transition">• Tranh dán tường, decal kính văn phòng</a></li>
                  </ul>
                </div>

                <div class="col-span-2">
                  <a href="#cat-nganh-nghe" onclick="selectCategoryFilter('nganh-nghe')" class="block text-[12.5px] font-bold text-brand-navy uppercase border-b border-slate-200 pb-1.5 mb-2 hover:text-brand-red">
                    Dịch vụ theo ngành nghề
                  </a>
                  <ul class="grid grid-cols-2 gap-x-4 gap-y-1.5 text-[12.5px] text-slate-600">
                    <li><a href="#cat-nganh-nghe" onclick="selectCategoryFilter('nganh-nghe')" class="hover:text-brand-red transition">• Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                    <li><a href="#cat-nganh-nghe" onclick="selectCategoryFilter('nganh-nghe')" class="hover:text-brand-red transition">• Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                    <li><a href="#cat-nganh-nghe" onclick="selectCategoryFilter('nganh-nghe')" class="hover:text-brand-red transition">• Bảng hiệu Shop thời trang / Showroom</a></li>
                    <li><a href="#cat-nganh-nghe" onclick="selectCategoryFilter('nganh-nghe')" class="hover:text-brand-red transition">• Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                  </ul>
                </div>
              </div>
            </div>
          </li>

          <!-- Menu Dropdown cho DỰ ÁN ĐÃ LÀM -->
          <li class="shrink-0 relative nav-dropdown-parent">
            <a href="#du-an"
              class="flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-blue transition">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
              </svg>
            </a>
            <div class="nav-dropdown-panel absolute left-0 top-full w-64 bg-white text-slate-800 rounded-b-xl shadow-xl border border-slate-200 py-2 z-50">
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] hover:bg-slate-50 hover:text-brand-red">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] hover:bg-slate-50 hover:text-brand-red">Hộp đèn / LED vẫy</a>
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] hover:bg-slate-50 hover:text-brand-red">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" class="block px-4 py-2 text-[12.5px] hover:bg-slate-50 hover:text-brand-red">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia"
              class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-blue transition">
              BẢNG GIÁ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc"
              class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-blue transition">
              TIN TỨC
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he"
              class="block px-2.5 xl:px-3.5 py-2.5 text-[11.5px] xl:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap hover:bg-brand-blue transition">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC NHANH DÀNH CHO ĐIỆN THOẠI (gọn đẹp, vuốt ngang không tràn trang) -->
    <div class="lg:hidden w-full bg-brand-navy text-white border-t border-brand-navyDark">
      <div class="flex items-center overflow-x-auto no-scrollbar px-2 py-2 gap-1.5">
        <a href="#trang-chu" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Trang chủ</a>
        <a href="#cat-chu-noi" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Chữ nổi</a>
        <a href="#cat-hop-den" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Hộp đèn</a>
        <a href="#cat-den-led" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Đèn LED</a>
        <a href="#cat-mat-dung" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Mặt dựng Alu</a>
        <a href="#cat-nganh-nghe" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Ngành nghề</a>
        <a href="#du-an" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Dự án</a>
        <a href="#bang-gia" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Bảng giá</a>
        <a href="#tin-tuc" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Tin tức</a>
        <a href="#lien-he" class="px-2.5 py-1 text-[11px] font-semibold uppercase whitespace-nowrap rounded bg-white/10">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== DRAWER MENU TRÊN ĐIỆN THOẠI ==================== -->
  <div id="mobile-drawer-overlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
  <aside id="mobile-drawer" class="fixed top-0 left-0 h-full w-[82vw] max-w-[320px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-navy text-white">
      <span class="text-sm font-bold uppercase tracking-wide">Danh mục Ngọc Huy</span>
      <button type="button" id="mobile-menu-close" aria-label="Đóng menu" class="p-1.5 rounded hover:bg-white/10">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>
    <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-[13px] font-medium">
      <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 text-slate-800 hover:bg-slate-50 font-semibold">TRANG CHỦ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 text-slate-800 hover:bg-slate-50 font-semibold">GIỚI THIỆU</a>

      <!-- Accordion Dịch vụ -->
      <div>
        <button type="button" id="mobile-sub-services-btn" class="w-full flex items-center justify-between px-4 py-3 text-slate-800 hover:bg-slate-50 font-semibold">
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <svg id="mobile-sub-services-icon" class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
          </svg>
        </button>
        <div id="mobile-sub-services" class="bg-slate-50 px-4 py-2 space-y-2 text-[12.5px]">
          <a href="#cat-chu-noi" class="mobile-nav-link block py-1 text-brand-navy font-semibold">1. Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" class="mobile-nav-link block py-1 text-brand-navy font-semibold">2. Bảng hiệu hộp đèn</a>
          <a href="#cat-den-led" class="mobile-nav-link block py-1 text-brand-navy font-semibold">3. Bảng hiệu đèn LED & Điện tử</a>
          <a href="#cat-mat-dung" class="mobile-nav-link block py-1 text-brand-navy font-semibold">4. Mặt dựng & Trang trí nội ngoại thất</a>
          <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1 text-brand-navy font-semibold">5. Dịch vụ theo ngành nghề</a>
        </div>
      </div>

      <a href="#du-an" class="mobile-nav-link block px-4 py-3 text-slate-800 hover:bg-slate-50 font-semibold">DỰ ÁN ĐÃ LÀM</a>
      <a href="#bang-gia" class="mobile-nav-link block px-4 py-3 text-slate-800 hover:bg-slate-50 font-semibold">BẢNG GIÁ</a>
      <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 text-slate-800 hover:bg-slate-50 font-semibold">TIN TỨC</a>
      <a href="#lien-he" class="mobile-nav-link block px-4 py-3 text-slate-800 hover:bg-slate-50 font-semibold">LIÊN HỆ</a>
    </div>
    <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
      <p class="font-bold text-brand-navy">QUẢNG CÁO NGỌC HUY</p>
      <p>27 Chu Huy Mân, Hiệp Đức, TP. Đà Nẵng</p>
      <p>Hotline / Zalo: <a href="tel:0909017003" class="font-bold text-brand-red">0909.017.003</a></p>
    </div>
  </aside>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main id="trang-chu" class="w-full">

    <!-- ==================== 2 BANNER TỰ TRƯỢT 3 GIÂY (PC: 1920x1000 | MOBILE: 300x250) ==================== -->
    <section aria-label="Banner Quảng Cáo Ngọc Huy" class="w-full pt-2 md:pt-3">
      <div class="nh-container">
        <div class="hero-banner-box rounded-xl shadow-md border border-slate-200">
          <div id="banner-track" class="banner-track">

            <!-- SLIDE 1: Nền màu đậm, chữ nổi bật cách xa viền banner, không thiếu chữ trên Mobile & PC -->
            <div class="banner-slide">
              <!-- Ảnh nền thực tế mờ nhẹ + Lớp phủ màu đậm giúp chữ cực dễ đọc -->
              <img
                src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w1600"
                alt="Thi công bảng hiệu quảng cáo mặt dựng Alu Ngọc Huy"
                referrerpolicy="no-referrer"
                onerror="handleImgError(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'QUANG CAO NGOC HUY')"
                class="absolute inset-0 w-full h-full object-cover opacity-30"
              >
              <div class="absolute inset-0" style="background: linear-gradient(125deg, rgba(7, 24, 56, 0.95) 0%, rgba(11, 44, 93, 0.90) 55%, rgba(127, 20, 28, 0.84) 100%);"></div>

              <!-- Vùng nội dung an toàn cách xa 4 viền banner (đảm bảo 100% chữ nằm gọn trong banner) -->
              <div class="relative z-10 w-full h-full flex items-center px-7 py-6 sm:px-12 sm:py-8 md:px-20 md:py-14 lg:px-28 lg:py-20">
                <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-10">
                  <!-- Nội dung chữ nổi bật -->
                  <div class="md:col-span-7 text-left text-white space-y-2 sm:space-y-3 md:space-y-5">
                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400">
                      QUẢNG CÁO NGỌC HUY • ĐÀ NẴNG
                    </p>
                    <h1 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight text-white">
                      THI CÔNG BẢNG HIỆU QUẢNG CÁO CHUYÊN NGHIỆP
                    </h1>
                    <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-200 leading-relaxed max-w-2xl">
                      Chữ nổi Mica, Inox vàng gương 304, Tôn sơn tĩnh điện &amp; Ốp mặt dựng Alu trọn gói giá xưởng. Bền đẹp chuẩn thẩm mỹ.
                    </p>
                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2.5 md:gap-4">
                      <a href="#form-bao-gia"
                        class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide shadow-lg transition">
                        Nhận báo giá ngay
                      </a>
                      <a href="#dich-vu"
                        class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3.5 rounded-lg border border-white/50 bg-white/10 hover:bg-white/20 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                        Xem mẫu bảng hiệu
                      </a>
                    </div>
                  </div>

                  <!-- Khung ảnh sản phẩm nổi bật bên phải trên màn hình lớn -->
                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-[440px] bg-white/10 backdrop-blur-sm border border-white/20 rounded-2xl p-3 shadow-2xl">
                      <div class="grid grid-cols-2 gap-2.5">
                        <img
                          src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w600"
                          alt="Chữ nổi mica vàng viền inox"
                          referrerpolicy="no-referrer"
                          onerror="handleImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'Chu noi Mica')"
                          class="w-full aspect-square object-cover rounded-xl"
                        >
                        <img
                          src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w600"
                          alt="Chữ nổi inox vàng đồng 304"
                          referrerpolicy="no-referrer"
                          onerror="handleImgError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'Chu noi Inox')"
                          class="w-full aspect-square object-cover rounded-xl"
                        >
                      </div>
                      <p class="text-center text-xs lg:text-sm font-semibold text-amber-300 mt-2.5">
                        Khảo sát &amp; thiết kế tận nơi • Hotline 0909.017.003
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- SLIDE 2: Nền màu đậm, chữ nổi bật cách xa viền banner, không thiếu chữ trên Mobile & PC -->
            <div class="banner-slide">
              <img
                src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w1600"
                alt="Thi công hộp đèn LED và Neon Sign nghệ thuật"
                referrerpolicy="no-referrer"
                onerror="handleImgError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'HOP DEN LED')"
                class="absolute inset-0 w-full h-full object-cover opacity-30"
              >
              <div class="absolute inset-0" style="background: linear-gradient(125deg, rgba(14, 23, 46, 0.96) 0%, rgba(18, 49, 98, 0.90) 58%, rgba(16, 75, 115, 0.85) 100%);"></div>

              <div class="relative z-10 w-full h-full flex items-center px-7 py-6 sm:px-12 sm:py-8 md:px-20 md:py-14 lg:px-28 lg:py-20">
                <div class="w-full grid grid-cols-1 md:grid-cols-12 items-center gap-4 md:gap-10">
                  <div class="md:col-span-7 text-left text-white space-y-2 sm:space-y-3 md:space-y-5">
                    <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-400">
                      SÁNG NỔI BẬT NGÀY &amp; ĐÊM
                    </p>
                    <h2 class="text-[17px] sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight tracking-tight text-white">
                      HỘP ĐÈN MICA – BIỂN LED MA TRẬN – NEON SIGN
                    </h2>
                    <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-200 leading-relaxed max-w-2xl">
                      Giải pháp bảng hiệu thu hút khách cho Spa, Quán Cafe, Shop thời trang &amp; Văn phòng công ty. Thi công nhanh, bảo hành chu đáo.
                    </p>
                    <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2.5 md:gap-4">
                      <a href="#du-an"
                        class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-7 md:py-3.5 rounded-lg bg-amber-500 hover:bg-amber-600 text-slate-950 text-[11px] sm:text-xs md:text-sm font-bold uppercase tracking-wide shadow-lg transition">
                        Xem dự án đã làm
                      </a>
                      <a href="#bang-gia"
                        class="inline-flex items-center justify-center px-3.5 py-2 sm:px-5 sm:py-2.5 md:px-6 md:py-3.5 rounded-lg border border-white/50 bg-white/10 hover:bg-white/20 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                        Tham khảo bảng giá
                      </a>
                    </div>
                  </div>

                  <div class="hidden md:flex md:col-span-5 justify-end">
                    <div class="w-full max-w-[440px] bg-white/10 backdrop-blur-sm border border-white/20 rounded-2xl p-3 shadow-2xl">
                      <div class="grid grid-cols-2 gap-2.5">
                        <img
                          src="https://drive.google.com/thumbnail?id=1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk&sz=w600"
                          alt="Hộp đèn hút nổi mica"
                          referrerpolicy="no-referrer"
                          onerror="handleImgError(this, '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk', 'Hop den Mica')"
                          class="w-full aspect-square object-cover rounded-xl"
                        >
                        <img
                          src="https://drive.google.com/thumbnail?id=1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8&sz=w600"
                          alt="Hộp đèn LED vẫy"
                          referrerpolicy="no-referrer"
                          onerror="handleImgError(this, '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8', 'LED vay')"
                          class="w-full aspect-square object-cover rounded-xl"
                        >
                      </div>
                      <p class="text-center text-xs lg:text-sm font-semibold text-amber-300 mt-2.5">
                        Xưởng sản xuất trực tiếp • 27 Chu Huy Mân, Hiệp Đức
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển slide trái / phải (gọn sát mép, không che chữ) -->
          <button type="button" id="banner-prev" aria-label="Slide trước"
            class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
            </svg>
          </button>
          <button type="button" id="banner-next" aria-label="Slide tiếp theo"
            class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
            </svg>
          </button>

          <!-- Chấm chỉ báo slide -->
          <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" class="banner-dot w-6 h-1.5 sm:h-2 rounded-full bg-white transition-all" data-slide="0" aria-label="Banner 1"></button>
            <button type="button" class="banner-dot w-2.5 h-1.5 sm:h-2 rounded-full bg-white/45 transition-all" data-slide="1" aria-label="Banner 2"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN FLATSOME) ==================== -->
    <section id="dich-vu" class="w-full py-7 md:py-10">
      <div class="nh-container">
        <!-- Thanh lọc danh mục nhỏ gọn để khách chọn nhanh trên PC & Mobile -->
        <div class="flex flex-wrap items-center justify-between gap-3 mb-6 pb-3 border-b border-slate-200">
          <div>
            <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-navy uppercase tracking-tight">
              DỊCH VỤ &amp; LOẠI BẢNG HIỆU
            </h2>
          </div>
          <div id="category-tabs" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar max-w-full py-0.5">
            <button type="button" data-filter="all" class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-brand-navy text-white transition">Tất cả</button>
            <button type="button" data-filter="chu-noi" class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Bảng hiệu chữ nổi</button>
            <button type="button" data-filter="hop-den" class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Bảng hiệu hộp đèn</button>
            <button type="button" data-filter="den-led" class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Đèn LED &amp; Điện tử</button>
            <button type="button" data-filter="mat-dung" class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Mặt dựng &amp; Nội ngoại thất</button>
            <button type="button" data-filter="nganh-nghe" class="cat-tab-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">Theo ngành nghề</button>
          </div>
        </div>

        <!-- Container hiển thị từng danh mục sản phẩm (render tự động từ dữ liệu chuẩn) -->
        <div id="catalog-sections" class="space-y-9 md:space-y-12"></div>
      </div>
    </section>

    <!-- ==================== DỰ ÁN ĐÃ LÀM ==================== -->
    <section id="du-an" class="w-full py-8 md:py-11 bg-brand-light border-y border-slate-200">
      <div class="nh-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold text-brand-navy uppercase">
            DỰ ÁN ĐÃ LÀM
          </h2>
          <a href="#form-bao-gia" class="text-xs font-semibold text-brand-red hover:underline whitespace-nowrap">
            Đặt thi công tương tự &rarr;
          </a>
        </div>
        <!-- 2 cột trên điện thoại, 4 cột trên máy tính -->
        <div id="projects-grid" class="grid grid-cols-2 md:grid-cols-4 gap-3 sm:gap-4 md:gap-5"></div>
      </div>
    </section>

    <!-- ==================== BẢNG GIÁ THAM KHẢO ==================== -->
    <section id="bang-gia" class="w-full py-8 md:py-11 bg-white">
      <div class="nh-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold text-brand-navy uppercase">
            BẢNG GIÁ THI CÔNG THAM KHẢO
          </h2>
          <span class="text-[11.5px] text-slate-500 hidden sm:inline">Giá ưu đãi trực tiếp tại xưởng Ngọc Huy</span>
        </div>

        <div class="w-full overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
          <table class="w-full text-left border-collapse min-w-[560px]">
            <thead>
              <tr class="bg-brand-navy text-white text-xs uppercase">
                <th class="py-3 px-4 font-semibold">Hạng mục bảng hiệu / dịch vụ</th>
                <th class="py-3 px-4 font-semibold">Quy cách vật liệu phổ biến</th>
                <th class="py-3 px-4 font-semibold">Đơn giá tham khảo</th>
                <th class="py-3 px-4 font-semibold text-center">Báo giá</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-[13px]">
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-800">Bảng hiệu chữ nổi Mica / Inox 304</td>
                <td class="py-3 px-4 text-slate-600">Mica Đài Loan 3mm, viền Inox vàng gương, gắn LED module siêu sáng</td>
                <td class="py-3 px-4 font-bold text-brand-red">850.000₫ – 2.800.000₫ /m²</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Bảng hiệu chữ nổi Mica / Inox 304')" class="px-3 py-1.5 rounded bg-brand-navy hover:bg-brand-blue text-white text-xs font-semibold">Chọn</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-800">Ốp mặt dựng Alu (Aluminium)</td>
                <td class="py-3 px-4 text-slate-600">Khung sắt hộp mạ kẽm 25x25, tấm Alu Alcorest / Triều Chen dày 3mm</td>
                <td class="py-3 px-4 font-bold text-brand-red">550.000₫ – 850.000₫ /m²</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Ốp mặt dựng Alu (Aluminium)')" class="px-3 py-1.5 rounded bg-brand-navy hover:bg-brand-blue text-white text-xs font-semibold">Chọn</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-800">Hộp đèn bạt Hiflex / Hút nổi Mica</td>
                <td class="py-3 px-4 text-slate-600">Khung sắt sơn chống rỉ, bạt 3M/Hiflex xuyên sáng hoặc Mica hút nổi 40x60cm</td>
                <td class="py-3 px-4 font-bold text-brand-red">450.000₫ – 1.250.000₫ /bộ</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Hộp đèn bạt Hiflex / Hút nổi Mica')" class="px-3 py-1.5 rounded bg-brand-navy hover:bg-brand-blue text-white text-xs font-semibold">Chọn</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-800">Biển LED ma trận / LED vẫy / Neon Sign</td>
                <td class="py-3 px-4 text-slate-600">LED P10 full màu, LED Neon Flex silicon chống nước, nguồn 5V/12V chính hãng</td>
                <td class="py-3 px-4 font-bold text-brand-red">1.350.000₫ – 6.500.000₫ /m²</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Biển LED ma trận / LED vẫy / Neon Sign')" class="px-3 py-1.5 rounded bg-brand-navy hover:bg-brand-blue text-white text-xs font-semibold">Chọn</button>
                </td>
              </tr>
              <tr class="hover:bg-slate-50">
                <td class="py-3 px-4 font-semibold text-slate-800">Vách ngăn CNC / Tranh dán tường 3D</td>
                <td class="py-3 px-4 text-slate-600">Cắt CNC tấm Fomex/Gỗ MDF/Alu sắc nét, in UV tranh dán tường độ bền cao</td>
                <td class="py-3 px-4 font-bold text-brand-red">280.000₫ – 950.000₫ /m²</td>
                <td class="py-3 px-4 text-center">
                  <button type="button" onclick="prefillQuote('Vách ngăn CNC / Tranh dán tường 3D')" class="px-3 py-1.5 rounded bg-brand-navy hover:bg-brand-blue text-white text-xs font-semibold">Chọn</button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
        <p class="mt-2.5 text-xs text-slate-500">
          * Lưu ý: Đơn giá thực tế phụ thuộc vào kích thước, độ cao lắp đặt và vật liệu chi tiết. Liên hệ <strong>0909.017.003</strong> để khảo sát miễn phí và nhận báo giá tốt nhất.
        </p>
      </div>
    </section>

    <!-- ==================== GIỚI THIỆU NGẮN GỌN ==================== -->
    <section id="gioi-thieu" class="w-full py-8 md:py-11 bg-brand-light border-y border-slate-200">
      <div class="nh-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8 items-center">
          <div class="lg:col-span-5">
            <div class="rounded-xl overflow-hidden border border-slate-200 bg-white p-2 shadow-sm">
              <img
                src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w900"
                alt="Công trình thi công thực tế Quảng Cáo Ngọc Huy"
                referrerpolicy="no-referrer"
                onerror="handleImgError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'QUANG CAO NGOC HUY')"
                class="w-full aspect-[16/10] object-cover rounded-lg"
              >
            </div>
          </div>
          <div class="lg:col-span-7 space-y-3.5">
            <h2 class="text-base sm:text-lg md:text-xl font-extrabold text-brand-navy uppercase">
              GIỚI THIỆU CÔNG TY TNHH IN - QUẢNG CÁO NGỌC HUY
            </h2>
            <p class="text-[13.5px] md:text-sm text-slate-600 leading-relaxed">
              <strong>Quảng Cáo Ngọc Huy</strong> (MST: 4001328457) tọa lạc tại <strong>27 Chu Huy Mân, Hiệp Đức, TP. Đà Nẵng</strong> là đơn vị chuyên thiết kế, gia công và thi công trọn gói các hạng mục bảng hiệu quảng cáo, chữ nổi Mica – Inox – Alu, hộp đèn siêu sáng, màn hình LED, mặt dựng Aluminium và trang trí nội ngoại thất CNC.
            </p>
            <p class="text-[13.5px] md:text-sm text-slate-600 leading-relaxed">
              Với xưởng sản xuất trực tiếp cùng đội ngũ thợ tay nghề cao, chúng tôi luôn đặt chất lượng vật tư, tính thẩm mỹ sắc nét và tiến độ bàn giao đúng hẹn lên hàng đầu cho mọi cửa hàng, quán cafe, spa, showroom và doanh nghiệp tại Đà Nẵng và khu vực lân cận.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
              <div class="bg-white rounded-lg border border-slate-200 p-3 text-center">
                <p class="text-lg font-extrabold text-brand-navy">100%</p>
                <p class="text-[11.5px] text-slate-600 mt-0.5">Gia công tại xưởng</p>
              </div>
              <div class="bg-white rounded-lg border border-slate-200 p-3 text-center">
                <p class="text-lg font-extrabold text-brand-red">24/7</p>
                <p class="text-[11.5px] text-slate-600 mt-0.5">Tư vấn &amp; báo giá</p>
              </div>
              <div class="bg-white rounded-lg border border-slate-200 p-3 text-center">
                <p class="text-lg font-extrabold text-brand-navy">12–24T</p>
                <p class="text-[11.5px] text-slate-600 mt-0.5">Bảo hành công trình</p>
              </div>
              <div class="bg-white rounded-lg border border-slate-200 p-3 text-center">
                <p class="text-lg font-extrabold text-brand-red">Miễn phí</p>
                <p class="text-[11.5px] text-slate-600 mt-0.5">Khảo sát đo đạc</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== DANH MỤC CÁC BÀI VIẾT (TIN TỨC TRANG CHỦ) ==================== -->
    <section id="tin-tuc" class="w-full py-8 md:py-11 bg-white">
      <div class="nh-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base md:text-lg font-extrabold text-brand-navy uppercase">
            TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU
          </h2>
          <span class="text-xs text-slate-500 hidden sm:inline">Cập nhật kiến thức chọn vật liệu quảng cáo</span>
        </div>

        <div id="news-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 md:gap-5"></div>
      </div>
    </section>

    <!-- ==================== FORM YÊU CẦU & BÁO GIÁ + GOOGLE MAP + FANPAGE FACEBOOK ==================== -->
    <section id="lien-he" class="w-full py-8 md:py-12 bg-brand-light border-t border-slate-200">
      <div class="nh-container space-y-8">
        <!-- Hàng 1: Form Yêu Cầu Báo Giá + Fanpage Facebook -->
        <div id="form-bao-gia" class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- Cột trái: Form Yêu Cầu & Báo Giá -->
          <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 p-5 sm:p-6 shadow-sm flex flex-col justify-between">
            <div>
              <h2 class="text-base sm:text-lg font-extrabold text-brand-navy uppercase mb-1">
                YÊU CẦU TƯ VẤN &amp; BÁO GIÁ NHANH
              </h2>
              <p class="text-xs sm:text-[13px] text-slate-500 mb-5">
                Để lại thông tin kích thước hoặc nhu cầu, kỹ thuật Quảng Cáo Ngọc Huy sẽ liên hệ báo giá chi tiết trong 15 phút.
              </p>

              <form id="quote-form" class="space-y-3.5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div>
                    <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                    <input type="text" id="q-name" required placeholder="Nhập họ tên của bạn"
                      class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy">
                  </div>
                  <div>
                    <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                    <input type="tel" id="q-phone" required placeholder="VD: 0909.xxx.xxx"
                      class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy">
                  </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div>
                    <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu / dịch vụ</label>
                    <select id="q-service"
                      class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-navy">
                      <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                      <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                      <option value="Bảng hiệu đèn LED & Điện tử (Ma trận / Neon / Màn hình)">Bảng hiệu đèn LED &amp; Điện tử (Ma trận / Neon / Màn hình)</option>
                      <option value="Mặt dựng Alu & Trang trí CNC / Tranh 3D">Mặt dựng Alu &amp; Trang trí CNC / Tranh 3D</option>
                      <option value="Bảng hiệu theo ngành nghề (Spa / Cafe / Shop / Công ty)">Bảng hiệu theo ngành nghề (Spa / Cafe / Shop / Công ty)</option>
                    </select>
                  </div>
                  <div>
                    <label for="q-size" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến / Địa chỉ lắp đặt</label>
                    <input type="text" id="q-size" placeholder="VD: Ngang 4m x Cao 1.2m, Hiệp Đức"
                      class="w-full h-10 px-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy">
                  </div>
                </div>

                <div>
                  <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                  <textarea id="q-note" rows="3" placeholder="Mô tả nội dung bảng hiệu, màu sắc mong muốn hoặc thời gian cần hoàn thiện..."
                    class="w-full p-3 text-[13px] border border-slate-300 rounded-lg focus:outline-none focus:border-brand-navy"></textarea>
                </div>

                <div id="quote-feedback" class="hidden p-3 rounded-lg text-xs font-medium"></div>

                <div class="flex flex-wrap items-center gap-3 pt-1">
                  <button type="submit"
                    class="px-6 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-[13px] font-bold uppercase tracking-wide shadow transition">
                    Gửi yêu cầu báo giá
                  </button>
                  <a href="https://zalo.me/0909017003" target="_blank" rel="noopener noreferrer"
                    class="px-4 py-2.5 rounded-lg border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white text-xs sm:text-[13px] font-semibold transition">
                    Nhắn Zalo: 0909.017.003
                  </a>
                </div>
              </form>
            </div>
          </div>

          <!-- Cột phải: Fanpage Facebook Quảng Cáo Ngọc Huy ra ngoài trang chủ -->
          <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 p-5 sm:p-6 shadow-sm flex flex-col">
            <div class="flex items-center justify-between gap-2 mb-3">
              <h2 class="text-sm sm:text-base font-extrabold text-brand-navy uppercase">
                FANPAGE QUẢNG CÁO NGỌC HUY
              </h2>
              <a href="https://www.facebook.com/ngochuyquangcao/" target="_blank" rel="noopener noreferrer"
                class="text-xs font-semibold text-blue-600 hover:underline whitespace-nowrap">
                Mở Facebook &rarr;
              </a>
            </div>

            <!-- Thẻ giới thiệu Fanpage trực quan (hiển thị ổn định trên mọi trình duyệt) -->
            <div class="rounded-xl border border-slate-200 overflow-hidden mb-3 bg-slate-50">
              <div class="bg-gradient-to-r from-brand-navy to-brand-blue p-3.5 flex items-center gap-3 text-white">
                <img
                  src="https://drive.google.com/thumbnail?id=1P6acExoU2Gj-0bEF5zsAifsEsKGRdptN&sz=w200"
                  alt="Avatar Fanpage Quảng Cáo Ngọc Huy"
                  referrerpolicy="no-referrer"
                  onerror="handleImgError(this, '1P6acExoU2Gj-0bEF5zsAifsEsKGRdptN', 'NH')"
                  class="w-12 h-12 rounded-lg bg-white object-contain p-1 shrink-0"
                >
                <div class="min-w-0 flex-1">
                  <p class="text-sm font-bold truncate">Quảng Cáo Ngọc Huy</p>
                  <p class="text-[11px] text-slate-200 truncate">facebook.com/ngochuyquangcao</p>
                </div>
                <a href="https://www.facebook.com/ngochuyquangcao/" target="_blank" rel="noopener noreferrer"
                  class="px-3 py-1.5 rounded-md bg-white text-brand-navy text-xs font-bold hover:bg-amber-400 transition shrink-0">
                  Theo dõi
                </a>
              </div>
              <!-- Facebook Page Plugin nhúng trực tiếp -->
              <div class="w-full overflow-hidden bg-white">
                <iframe
                  title="Fanpage Quảng Cáo Ngọc Huy"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fngochuyquangcao%2F&tabs=timeline&width=500&height=265&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  class="w-full h-[265px] border-0 block"
                  scrolling="no"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                  loading="lazy">
                </iframe>
              </div>
            </div>

            <p class="text-xs text-slate-500 mt-auto">
              Cập nhật hàng trăm mẫu công trình bảng hiệu mới nhất mỗi tuần tại Fanpage chính thức của Quảng Cáo Ngọc Huy.
            </p>
          </div>
        </div>

        <!-- Hàng 2: Bản đồ Google Maps ngoài trang chủ -->
        <div class="bg-white rounded-xl border border-slate-200 p-4 sm:p-5 shadow-sm">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <div>
              <h2 class="text-sm sm:text-base font-extrabold text-brand-navy uppercase">
                BẢN ĐỒ CHỈ ĐƯỜNG – QUẢNG CÁO NGỌC HUY
              </h2>
              <p class="text-xs text-slate-600 mt-0.5">
                Địa chỉ: <strong>27 Chu Huy Mân, Hiệp Đức, TP. Đà Nẵng</strong> • Hotline: <strong>0909.017.003</strong>
              </p>
            </div>
            <a href="https://www.google.com/maps/search/?api=1&query=27+Chu+Huy+M%C3%A2n,+Hi%E1%BB%87p+%C4%90%E1%BB%A9c,+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank" rel="noopener noreferrer"
              class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-brand-navy hover:bg-brand-blue text-white text-xs font-semibold transition">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/>
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/>
              </svg>
              Mở Google Maps
            </a>
          </div>
          <div class="w-full h-[280px] sm:h-[340px] rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
            <iframe
              title="Bản đồ 27 Chu Huy Mân, Hiệp Đức, TP. Đà Nẵng"
              src="https://maps.google.com/maps?q=27+Chu+Huy+M%C3%A2n,+Hi%E1%BB%87p+%C4%90%E1%BB%A9c,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
              class="w-full h-full border-0 block"
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade">
            </iframe>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER ==================== -->
  <footer class="w-full bg-brand-navyDark text-slate-300 pt-10 pb-20 md:pb-8">
    <div class="nh-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-white/10">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1P6acExoU2Gj-0bEF5zsAifsEsKGRdptN&sz=w300"
              alt="Logo Quảng Cáo Ngọc Huy"
              referrerpolicy="no-referrer"
              onerror="handleImgError(this, '1P6acExoU2Gj-0bEF5zsAifsEsKGRdptN', 'NGOC HUY')"
              class="h-10 w-auto max-w-[130px] object-contain bg-white rounded p-1"
            >
          </div>
          <p class="text-sm font-bold text-white uppercase">CÔNG TY TNHH IN - QUẢNG CÁO NGỌC HUY</p>
          <ul class="space-y-1.5 text-xs leading-relaxed">
            <li><strong>Địa chỉ:</strong> 27 Chu Huy Mân, Hiệp Đức, TP. Đà Nẵng</li>
            <li><strong>Hotline / Zalo:</strong> <a href="tel:0909017003" class="text-amber-400 font-bold hover:underline">0909.017.003</a></li>
            <li><strong>Website:</strong> <a href="https://quangcaongochuy.com" class="hover:text-white">quangcaongochuy.com</a></li>
            <li><strong>Fanpage:</strong> <a href="https://www.facebook.com/ngochuyquangcao/" target="_blank" rel="noopener noreferrer" class="hover:text-white">fb.com/ngochuyquangcao</a></li>
            <li><strong>Mã số thuế:</strong> 4001328457</li>
          </ul>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h3 class="text-xs font-bold text-white uppercase tracking-wider mb-3 pb-1.5 border-b border-white/15">
            Dịch vụ bảng hiệu
          </h3>
          <ul class="space-y-2 text-xs">
            <li><a href="#cat-chu-noi" class="hover:text-amber-400 transition">Bảng hiệu chữ nổi Mica / Inox / Alu</a></li>
            <li><a href="#cat-hop-den" class="hover:text-amber-400 transition">Bảng hiệu hộp đèn Hiflex / Hút nổi / LED vẫy</a></li>
            <li><a href="#cat-den-led" class="hover:text-amber-400 transition">Biển LED ma trận / Neon Sign / Màn hình LED</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-amber-400 transition">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-amber-400 transition">Bảng hiệu Spa, Cafe, Shop thời trang, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h3 class="text-xs font-bold text-white uppercase tracking-wider mb-3 pb-1.5 border-b border-white/15">
            Thông tin &amp; Hỗ trợ
          </h3>
          <ul class="space-y-2 text-xs">
            <li><a href="#gioi-thieu" class="hover:text-amber-400 transition">Giới thiệu Quảng Cáo Ngọc Huy</a></li>
            <li><a href="#du-an" class="hover:text-amber-400 transition">Dự án thi công thực tế</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-400 transition">Bảng giá thi công tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-400 transition">Tin tức &amp; kinh nghiệm làm biển hiệu</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-400 transition">Đăng ký khảo sát &amp; báo giá miễn phí</a></li>
          </ul>
        </div>

        <!-- Cột 4: Giờ làm việc -->
        <div>
          <h3 class="text-xs font-bold text-white uppercase tracking-wider mb-3 pb-1.5 border-b border-white/15">
            Giờ làm việc
          </h3>
          <ul class="space-y-2 text-xs">
            <li>Thứ 2 – Thứ 7: <span class="text-white font-semibold">07:30 – 17:30</span></li>
            <li>Chủ nhật &amp; Ngoài giờ: <span class="text-white font-semibold">Hỗ trợ qua Zalo / Hotline</span></li>
            <li class="pt-2">
              <a href="#form-bao-gia" class="inline-block px-4 py-2 rounded-lg bg-brand-red hover:bg-brand-redDark text-white font-semibold text-xs transition">
                Nhận báo giá ngay
              </a>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-slate-400">
        <p>&copy; 2026 <strong>Quảng Cáo Ngọc Huy</strong> (quangcaongochuy.com). Tất cả các quyền được bảo lưu.</p>
        <p>Thiết kế giao diện tối ưu tương thích UXBuilder Flatsome</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CỤM NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <!-- Trên máy tính: Góc phải dưới đẹp mắt | Trên điện thoại: Thanh gọn nổi hoặc cụm góc phải không tràn viền -->
  <div class="hidden md:flex fixed right-4 bottom-5 z-40 flex-col items-end gap-2.5">
    <!-- Zalo -->
    <a href="https://zalo.me/0909017003" target="_blank" rel="noopener noreferrer"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition">
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] text-[10px] font-extrabold flex items-center justify-center">Zalo</span>
      <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
    </a>
    <!-- Facebook -->
    <a href="https://www.facebook.com/ngochuyquangcao/" target="_blank" rel="noopener noreferrer"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465D1] text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition">
      <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
        <path d="M22 12a10 10 0 10-11.56 9.88v-6.99H7.9V12h2.54V9.8c0-2.5 1.49-3.89 3.78-3.89 1.09 0 2.24.2 2.24.2v2.46h-1.26c-1.24 0-1.63.77-1.63 1.56V12h2.77l-.44 2.89h-2.33v6.99A10 10 0 0022 12z"/>
      </svg>
      <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>
    <!-- Hotline -->
    <a href="tel:0909017003"
      class="relative contact-pulse flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white pl-3.5 pr-4 py-2.5 rounded-full shadow-lg transition">
      <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
      </svg>
      <span class="text-xs font-extrabold whitespace-nowrap">0909.017.003</span>
    </a>
  </div>

  <!-- Thanh liên hệ nổi bật dưới đáy dành riêng cho Điện thoại (100% vừa vặn màn hình, dễ bấm bằng ngón tay) -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_14px_rgba(0,0,0,0.08)] px-2 py-2">
    <div class="grid grid-cols-3 gap-2">
      <a href="https://zalo.me/0909017003" target="_blank" rel="noopener noreferrer"
        class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#0068FF] text-white text-xs font-bold">
        <span>Zalo</span>
      </a>
      <a href="https://www.facebook.com/ngochuyquangcao/" target="_blank" rel="noopener noreferrer"
        class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#1877F2] text-white text-xs font-bold">
        <span>Facebook</span>
      </a>
      <a href="tel:0909017003"
        class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-brand-red text-white text-xs font-bold">
        <span>Gọi ngay</span>
      </a>
    </div>
  </div>

  <!-- ==================== MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN ==================== -->
  <div id="product-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-5">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" id="product-modal-close" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-9 h-9 rounded-full bg-white/90 hover:bg-slate-100 border border-slate-200 text-slate-700 flex items-center justify-center shadow">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
      <div id="product-modal-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
  <div id="article-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/60 p-3 sm:p-5">
    <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button type="button" id="article-modal-close" aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-9 h-9 rounded-full bg-white/90 hover:bg-slate-100 border border-slate-200 text-slate-700 flex items-center justify-center shadow">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
      <div id="article-modal-body" class="p-5 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== DRAWER GIỎ HÀNG (CHUẨN FLATSOME) ==================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside id="cart-drawer" class="fixed top-0 right-0 h-full w-[90vw] max-w-[380px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="flex items-center justify-between px-4 py-3.5 bg-brand-navy text-white">
      <h3 class="text-sm font-bold uppercase tracking-wide">Giỏ hàng báo giá</h3>
      <button type="button" id="cart-close-btn" aria-label="Đóng giỏ hàng" class="p-1.5 rounded hover:bg-white/10">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
        </svg>
      </button>
    </div>
    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-medium text-slate-600">Tạm tính:</span>
        <span id="cart-total-price" class="text-base font-extrabold text-brand-red">0₫</span>
      </div>
      <button type="button" id="cart-checkout-btn"
        class="w-full py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs font-bold uppercase tracking-wide transition">
        Gửi danh sách nhận báo giá
      </button>
    </div>
  </aside>

  <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
  <div id="toast-box" class="fixed top-20 right-4 z-[60] hidden max-w-xs bg-brand-navy text-white text-xs font-medium px-4 py-3 rounded-xl shadow-xl border border-white/15"></div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    // Hàm chuyển đổi Google Drive File ID sang ảnh hiển thị nhanh & dự phòng đa tầng
    function getDriveImg(id, size = 800) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w${size}`;
    }

    function handleImgError(img, id, label) {
      const step = parseInt(img.dataset.errStep || '0', 10);
      if (step === 0) {
        img.dataset.errStep = '1';
        img.src = `https://lh3.googleusercontent.com/d/${id}=w800`;
      } else if (step === 1) {
        img.dataset.errStep = '2';
        img.src = `https://placehold.co/600x600/0b2c5d/ffffff?text=${encodeURIComponent(label || 'Ngọc Huy')}`;
      }
    }

    // Định dạng tiền tệ chuẩn Việt Nam (Flatsome WooCommerce)
    function formatVND(amount) {
      return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    // ==================== DỮ LIỆU DANH MỤC & SẢN PHẨM ĐẦY ĐỦ ====================
    const CATEGORIES = [
      {
        id: 'chu-noi',
        anchor: 'cat-chu-noi',
        title: 'Bảng hiệu chữ nổi',
        products: [
          {
            id: 'sp-1',
            name: 'Chữ nổi mica vàng, viền inox vàng gương',
            subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
            driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
            oldPrice: 1450000,
            price: 1190000,
            unit: '/m²',
            discount: 18,
            desc: 'Mặt chữ nổi Mica Đài Loan màu vàng sắc nét kết hợp hông viền Inox 304 vàng gương sáng bóng, tùy chọn gắn LED hắt sáng mặt hoặc không đèn.'
          },
          {
            id: 'sp-2',
            name: 'Chữ nổi inox vàng đồng 304',
            subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
            driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
            oldPrice: 2800000,
            price: 2350000,
            unit: '/m²',
            discount: 16,
            desc: 'Gia công Inox 304 chống gỉ tuyệt đối ngoài trời, uốn nổi 3D chuẩn laser sắc cạnh, sang trọng đẳng cấp cho mặt tiền công ty và showroom.'
          },
          {
            id: 'sp-3',
            name: 'Chữ Tôn Sơn Tĩnh Điện',
            subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
            driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
            oldPrice: 1650000,
            price: 1390000,
            unit: '/m²',
            discount: 15,
            desc: 'Chữ nổi tôn mạ kẽm dày dặn phủ sơn tĩnh điện bền màu trên 10 năm, phù hợp làm bộ chữ kích thước lớn gắn trên tòa nhà và nhà xưởng.'
          },
          {
            id: 'sp-4',
            name: 'Chữ nổi Alu',
            subCategory: 'Chữ nổi Alu',
            driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
            oldPrice: 1150000,
            price: 950000,
            unit: '/m²',
            discount: 17,
            desc: 'Chữ nổi Aluminium nhẹ, chịu nắng mưa cực tốt, đa dạng màu sắc và độ dày, chi phí tiết kiệm tối đa cho cửa hàng kinh doanh.'
          }
        ]
      },
      {
        id: 'hop-den',
        anchor: 'cat-hop-den',
        title: 'Bảng hiệu hộp đèn',
        products: [
          {
            id: 'sp-5',
            name: 'Hộp đèn in bạt Hiflex',
            subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
            driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
            oldPrice: 680000,
            price: 550000,
            unit: '/m²',
            discount: 19,
            desc: 'Hộp đèn khung sắt mạ kẽm bọc viền nhôm, in bạt Hiflex xuyên sáng hoặc bạt 3M cao cấp, lắp đèn LED tuýp/module chiếu sáng đều.'
          },
          {
            id: 'sp-6',
            name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
            subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
            driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
            oldPrice: 1350000,
            price: 1090000,
            unit: '/bộ',
            discount: 19,
            desc: 'Hộp đèn Mica ép hút nổi 3D 2 mặt kích thước 40x60cm, khung nhôm định hình sơn tĩnh điện, in UV trực tiếp sắc nét không phai màu.'
          },
          {
            id: 'sp-7',
            name: 'Hộp đèn siêu mỏng',
            subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
            driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
            oldPrice: 1450000,
            price: 1190000,
            unit: '/bộ',
            discount: 18,
            desc: 'Tranh điện hộp đèn siêu mỏng nắp hít nam châm hoặc nắp bật dễ thay nội dung, ánh sáng LED thanh tỏa đều sang trọng cho menu quán, spa.'
          },
          {
            id: 'sp-8',
            name: 'Hộp Đèn LED Vẫy',
            subCategory: 'Hộp đèn LED vẫy',
            driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
            oldPrice: 1850000,
            price: 1490000,
            unit: '/bộ',
            discount: 19,
            desc: 'Biển LED vẫy 2 mặt hiệu ứng chớp nháy thu hút người đi đường từ xa, bóng LED đúc chống nước tiết kiệm điện năng.'
          }
        ]
      },
      {
        id: 'den-led',
        anchor: 'cat-den-led',
        title: 'Bảng hiệu đèn LED & Điện tử',
        products: [
          {
            id: 'sp-9',
            name: 'Biển LED ma trận',
            subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
            driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
            oldPrice: 6500000,
            price: 5450000,
            unit: '/m²',
            discount: 16,
            desc: 'Bảng hiệu LED ma trận P10 chạy chữ 1 màu, 3 màu hoặc Full Color, thay đổi nội dung khuyến mãi linh hoạt ngay trên điện thoại qua Wifi.'
          },
          {
            id: 'sp-10',
            name: 'Thi công đèn Neon Sign LED',
            subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
            driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
            oldPrice: 1500000,
            price: 1250000,
            unit: '/bộ',
            discount: 17,
            desc: 'Đèn LED Neon Flex silicon uốn chữ nghệ thuật gắn trên nền Mica trong suốt, an toàn điện 12V, tạo điểm nhấn check-in cực nổi bật.'
          },
          {
            id: 'sp-11',
            name: 'Màn hình LED quảng cáo',
            subCategory: 'Màn hình LED quảng cáo',
            driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
            oldPrice: 14500000,
            price: 12500000,
            unit: '/m²',
            discount: 14,
            desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời độ phân giải cao, trình chiếu video sống động, chống chịu thời tiết bền bỉ.'
          }
        ]
      },
      {
        id: 'mat-dung',
        anchor: 'cat-mat-dung',
        title: 'Mặt dựng & Trang trí nội ngoại thất',
        products: [
          {
            id: 'sp-12',
            name: 'Thi công tấm Alu',
            subCategory: 'Ốp mặt dựng Alu (Aluminium)',
            driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
            oldPrice: 780000,
            price: 650000,
            unit: '/m²',
            discount: 17,
            desc: 'Ốp mặt dựng tấm Aluminium phẳng đẹp, phay rãnh gấp mép sắc sảo trên khung sắt hộp mạ kẽm chắc chắn, nâng tầm mặt tiền kinh doanh.'
          },
          {
            id: 'sp-13',
            name: 'Vách ngăn CNC',
            subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
            driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
            oldPrice: 950000,
            price: 790000,
            unit: '/m²',
            discount: 17,
            desc: 'Gia công cắt khắc CNC hoa văn tinh xảo trên nhựa Pima, gỗ MDF, tấm Alu trang trí phòng khách, spa, showroom và văn phòng.'
          },
          {
            id: 'sp-14',
            name: 'Tranh Dán Tường 3D',
            subCategory: 'Tranh dán tường, decal kính văn phòng',
            driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
            oldPrice: 360000,
            price: 290000,
            unit: '/m²',
            discount: 19,
            desc: 'In UV tranh dán tường 3D vải lụa cao cấp và decal mờ dán kính văn phòng, màu sắc trung thực, chống ẩm mốc, thi công sạch gọn.'
          }
        ]
      },
      {
        id: 'nganh-nghe',
        anchor: 'cat-nganh-nghe',
        title: 'Dịch vụ theo ngành nghề',
        products: [
          {
            id: 'sp-15',
            name: 'Bảng Quảng Cáo Spa',
            subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
            driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
            oldPrice: 6500000,
            price: 5400000,
            unit: '/trọn gói',
            discount: 17,
            desc: 'Thiết kế thi công trọn gói bảng hiệu Spa, Thẩm mỹ viện phong cách tinh tế, kết hợp chữ nổi Inox vàng gương và ánh sáng hắt chân sang trọng.'
          },
          {
            id: 'sp-16',
            name: 'Bảng hiệu Quán Cafe',
            subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
            driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
            oldPrice: 4800000,
            price: 3950000,
            unit: '/trọn gói',
            discount: 18,
            desc: 'Bảng hiệu Quán Cafe, Trà sữa, Nhà hàng ấn tượng với chữ nổi phát sáng, hộp đèn hút nổi và biển vẫy thu hút khách hàng trẻ.'
          },
          {
            id: 'sp-17',
            name: 'Bảng hiệu Shop thời trang',
            subCategory: 'Bảng hiệu Shop thời trang / Showroom',
            driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
            oldPrice: 5200000,
            price: 4290000,
            unit: '/trọn gói',
            discount: 18,
            desc: 'Thi công bảng hiệu Shop thời trang, Showroom hiện đại, làm nổi bật nhận diện thương hiệu và phong cách thẩm mỹ riêng biệt.'
          },
          {
            id: 'sp-18',
            name: 'Bảng hiệu Công ty',
            subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
            driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
            oldPrice: 3800000,
            price: 3150000,
            unit: '/trọn gói',
            discount: 17,
            desc: 'Thi công bảng hiệu mặt tiền công ty, biển tên công ty Inox ăn mòn, chữ nổi tòa nhà và nhà xưởng đúng quy chuẩn chuyên nghiệp.'
          }
        ]
      }
    ];

    // ==================== DỮ LIỆU 4 DỰ ÁN ĐÃ LÀM ====================
    const PROJECTS = [
      {
        id: 'da-1',
        name: 'Quán sữa chua cô Tây',
        categoryLabel: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        desc: 'Hạng mục ốp mặt dựng Alu mặt tiền kết hợp bộ chữ nổi Mica có đèn sáng nổi bật, bàn giao hoàn thiện nhanh chóng đúng tiến độ khai trương.'
      },
      {
        id: 'da-2',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        categoryLabel: 'Hộp đèn / LED vẫy',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        desc: 'Thi công hệ thống hộp đèn quảng cáo và bảng hiệu chuẩn bộ nhận diện thương hiệu văn phòng bảo hiểm nhân thọ Hàn Quốc.'
      },
      {
        id: 'da-3',
        name: 'Backdrop Quầy Lễ Tân',
        categoryLabel: 'Backdrop lễ tân / Văn phòng',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        desc: 'Thiết kế và lắp đặt Backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sắc nét, tạo ấn tượng chuyên nghiệp ngay từ cái nhìn đầu tiên.'
      },
      {
        id: 'da-4',
        name: 'Chữ nổi nghệ thuật',
        categoryLabel: 'Chữ nổi nghệ thuật / Neon Sign',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        desc: 'Gia công bộ chữ nổi nghệ thuật và đèn Neon Sign tạo điểm nhấn trang trí ấn tượng, bền đẹp với hiệu ứng ánh sáng thu hút.'
      }
    ];

    // ==================== DỮ LIỆU BÀI VIẾT TIN TỨC TRANG CHỦ ====================
    const ARTICLES = [
      {
        id: 'bv-1',
        title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 khi làm bảng hiệu ngoài trời?',
        date: '18/12/2026',
        category: 'Tư vấn vật liệu',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        excerpt: 'So sánh chi tiết độ bền, hiệu ứng ánh sáng ban đêm và chi phí giữa chữ nổi Mica Đài Loan và Inox 304 để chọn giải pháp tối ưu.',
        content: 'Khi thi công bảng hiệu mặt tiền tại khu vực miền Trung nắng gió như Đà Nẵng, việc chọn chất liệu chữ nổi quyết định trực tiếp đến tuổi thọ công trình. Chữ nổi Mica có ưu thế xuyên sáng đẹp, bảng màu phong phú và chi phí hợp lý. Trong khi đó, chữ nổi Inox 304 (vàng gương, trắng xước) lại vượt trội về độ sang trọng và khả năng chống oxy hóa. Giải pháp phổ biến nhất hiện nay là kết hợp mặt Mica phát sáng cùng viền hông Inox 304 vừa bền bỉ vừa thu hút cả ngày lẫn đêm.'
      },
      {
        id: 'bv-2',
        title: 'Kinh nghiệm làm bảng hiệu mặt dựng Alu bền đẹp trên 10 năm',
        date: '12/12/2026',
        category: 'Kỹ thuật thi công',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Quy chuẩn khung sắt mạ kẽm, độ dày nhôm Alu ngoài trời và kỹ thuật đi keo silicon chống thấm giúp mặt dựng không bong tróc.',
        content: 'Để mặt dựng Alu giữ được độ phẳng mịn lâu dài, khâu quan trọng nhất là gia cố khung sắt hộp mạ kẽm đúng khoảng cách chịu lực và sử dụng tấm Alu chuyên dụng ngoài trời (PVDF) dày tối thiểu 3mm với lớp nhôm 0.21mm trở lên. Tại Quảng Cáo Ngọc Huy, toàn bộ mối nối đều được phay rãnh gấp cạnh chuẩn xác và bắn keo trung tính chống thấm nước tuyệt đối.'
      },
      {
        id: 'bv-3',
        title: 'Top mẫu hộp đèn hút nổi & LED vẫy giúp quán Cafe, Spa hút khách buổi tối',
        date: '05/12/2026',
        category: 'Xu hướng thiết kế',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        excerpt: 'Hộp đèn hút nổi Mica 40x60cm và biển LED vẫy 2 mặt giúp tăng khả năng nhận diện từ hai chiều đường đi cực hiệu quả.',
        content: 'Khách đi đường thường nhìn thấy biển vẫy vuông góc với mặt tiền sớm hơn bảng hiệu chính từ 30 đến 50 mét. Việc kết hợp hộp đèn hút nổi Mica 2 mặt có logo sắc nét hoặc biển LED vẫy chớp sáng dịu mắt sẽ giúp quán Cafe, Spa, Shop thời trang nổi bật hẳn giữa dãy phố vào buổi tối mà chi phí đầu tư lại rất tiết kiệm.'
      },
      {
        id: 'bv-4',
        title: 'Quy trình khảo sát, thiết kế & thi công bảng hiệu trọn gói tại Quảng Cáo Ngọc Huy',
        date: '28/11/2026',
        category: 'Dịch vụ Ngọc Huy',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        excerpt: '4 bước làm việc minh bạch từ đo đạc tận nơi miễn phí, lên phối cảnh 3D duyệt mẫu đến sản xuất trực tiếp tại xưởng và bảo hành.',
        content: 'Quảng Cáo Ngọc Huy áp dụng quy trình 4 bước rõ ràng: (1) Tiếp nhận yêu cầu & khảo sát đo đạc thực tế miễn phí; (2) Tư vấn vật liệu phù hợp ngân sách và gửi bản thiết kế phối cảnh trực quan; (3) Gia công sản xuất trực tiếp tại xưởng với máy CNC, Laser hiện đại; (4) Thi công lắp đặt an toàn, nghiệm thu bàn giao và bảo hành dài hạn.'
      }
    ];

    // Danh sách phẳng tất cả sản phẩm để tìm kiếm và thêm giỏ hàng
    const ALL_PRODUCTS = CATEGORIES.flatMap(cat =>
      cat.products.map(p => ({ ...p, categoryId: cat.id, categoryTitle: cat.title }))
    );

    // ==================== RENDER DANH MỤC & SẢN PHẨM CHUẨN FLATSOME ====================
    let activeCategoryFilter = 'all';

    function renderCatalog(filterId = 'all') {
      activeCategoryFilter = filterId;
      const container = document.getElementById('catalog-sections');
      const filteredCats = filterId === 'all' ? CATEGORIES : CATEGORIES.filter(c => c.id === filterId);

      container.innerHTML = filteredCats.map(cat => `
        <div id="${cat.anchor}" class="scroll-mt-32">
          <!-- Tiêu đề danh mục nhỏ gọn chuẩn Flatsome -->
          <div class="flatsome-section-title">
            <h2 class="text-[13.5px] sm:text-[15px] md:text-base font-extrabold text-brand-navy uppercase tracking-tight">
              ${cat.title}
            </h2>
            <span class="text-[11.5px] text-slate-500 font-medium">${cat.products.length} mẫu</span>
          </div>

          <!-- Lưới sản phẩm: 2 cột trên điện thoại, 4 cột trên máy tính -->
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-4 md:gap-5">
            ${cat.products.map(p => `
              <article class="flatsome-card bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
                <!-- Ảnh sản phẩm + % giảm giá góc trái bên trên chuẩn Flatsome -->
                <div class="relative aspect-square bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductModal('${p.id}')">
                  <span class="absolute top-2 left-2 z-10 min-w-[38px] h-[24px] px-1.5 rounded bg-brand-red text-white text-[11px] font-bold flex items-center justify-center shadow-sm">
                    -${p.discount}%
                  </span>
                  <img
                    src="${getDriveImg(p.driveId, 700)}"
                    alt="${p.name}"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                    onerror="handleImgError(this, '${p.driveId}', '${p.name.replace(/'/g, '')}')"
                    class="w-full h-full object-cover"
                  >
                </div>

                <!-- Nội dung sản phẩm: Tên chữ nhỏ chuẩn Flatsome, không tràn hoặc thiếu chữ -->
                <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
                  <div>
                    <p class="text-[10.5px] sm:text-[11px] text-slate-500 mb-1 leading-snug break-words">
                      ${p.subCategory}
                    </p>
                    <h3 onclick="openProductModal('${p.id}')"
                      class="text-[12.5px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand-navy cursor-pointer leading-snug break-words mb-2">
                      ${p.name}
                    </h3>
                  </div>

                  <div>
                    <!-- Giá gốc gạch ngang + Giá khuyến mãi chuẩn Flatsome -->
                    <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2.5">
                      <span class="text-[11px] text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
                      <span class="text-[13px] sm:text-[14px] font-bold text-brand-red">${formatVND(p.price)}</span>
                      <span class="text-[10.5px] text-slate-500">${p.unit}</span>
                    </div>

                    <div class="grid grid-cols-2 gap-1.5">
                      <button type="button" onclick="addToCart('${p.id}')"
                        class="py-1.5 px-2 rounded-lg bg-brand-navy hover:bg-brand-blue text-white text-[11px] sm:text-[11.5px] font-semibold transition text-center">
                        + Giỏ hàng
                      </button>
                      <button type="button" onclick="openProductModal('${p.id}')"
                        class="py-1.5 px-2 rounded-lg border border-slate-300 hover:border-brand-navy text-slate-700 hover:text-brand-navy text-[11px] sm:text-[11.5px] font-semibold transition text-center">
                        Chi tiết
                      </button>
                    </div>
                  </div>
                </div>
              </article>
            `).join('')}
          </div>
        </div>
      `).join('');

      // Cập nhật trạng thái nút tab đang chọn
      document.querySelectorAll('.cat-tab-btn').forEach(btn => {
        if (btn.dataset.filter === filterId) {
          btn.className = 'cat-tab-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-brand-navy text-white transition';
        } else {
          btn.className = 'cat-tab-btn px-3 py-1.5 rounded-lg text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
        }
      });
    }

    function selectCategoryFilter(filterId) {
      renderCatalog('all');
      const targetCat = CATEGORIES.find(c => c.id === filterId);
      if (targetCat) {
        setTimeout(() => {
          const el = document.getElementById(targetCat.anchor);
          if (el) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }, 50);
      }
    }

    // ==================== RENDER DỰ ÁN ĐÃ LÀM ====================
    function renderProjects() {
      const grid = document.getElementById('projects-grid');
      grid.innerHTML = PROJECTS.map(proj => `
        <article onclick="openProjectModal('${proj.id}')"
          class="flatsome-card bg-white rounded-xl border border-slate-200 overflow-hidden cursor-pointer flex flex-col">
          <div class="relative aspect-[4/3] bg-slate-100 overflow-hidden">
            <img
              src="${getDriveImg(proj.driveId, 700)}"
              alt="${proj.name}"
              loading="lazy"
              referrerpolicy="no-referrer"
              onerror="handleImgError(this, '${proj.driveId}', '${proj.name.replace(/'/g, '')}')"
              class="w-full h-full object-cover"
            >
          </div>
          <div class="p-3 sm:p-3.5 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10.5px] sm:text-[11px] font-semibold text-brand-blue mb-1 leading-snug break-words">
                ${proj.categoryLabel}
              </p>
              <h3 class="text-[12.5px] sm:text-[13.5px] font-bold text-slate-800 leading-snug break-words">
                ${proj.name}
              </h3>
            </div>
            <p class="text-[11px] text-brand-red font-semibold mt-2">Xem hình thực tế &rarr;</p>
          </div>
        </article>
      `).join('');
    }

    // ==================== RENDER BÀI VIẾT TIN TỨC ====================
    function renderArticles() {
      const grid = document.getElementById('news-grid');
      grid.innerHTML = ARTICLES.map(art => `
        <article onclick="openArticleModal('${art.id}')"
          class="flatsome-card bg-white rounded-xl border border-slate-200 overflow-hidden cursor-pointer flex flex-col">
          <div class="aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="${getDriveImg(art.driveId, 600)}"
              alt="${art.title}"
              loading="lazy"
              referrerpolicy="no-referrer"
              onerror="handleImgError(this, '${art.driveId}', 'Tin tuc')"
              class="w-full h-full object-cover"
            >
          </div>
          <div class="p-3.5 flex-1 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between text-[11px] text-slate-400 mb-1.5">
                <span class="text-brand-blue font-semibold">${art.category}</span>
                <span>${art.date}</span>
              </div>
              <h3 class="text-[13px] font-bold text-slate-800 hover:text-brand-navy leading-snug mb-1.5">
                ${art.title}
              </h3>
              <p class="text-[12px] text-slate-600 leading-relaxed line-clamp-3">
                ${art.excerpt}
              </p>
            </div>
            <span class="inline-block mt-3 text-xs font-semibold text-brand-navy hover:text-brand-red">
              Đọc chi tiết &rarr;
            </span>
          </div>
        </article>
      `).join('');
    }

    // ==================== SLIDER BANNER TỰ TRƯỢT 3 GIÂY ====================
    let currentSlide = 0;
    const totalSlides = 2;
    let bannerTimer = null;

    function updateBannerSlide(index) {
      currentSlide = (index + totalSlides) % totalSlides;
      const track = document.getElementById('banner-track');
      if (track) {
        track.style.transform = `translateX(-${currentSlide * 100}%)`;
      }
      document.querySelectorAll('.banner-dot').forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.remove('w-2.5', 'bg-white/45');
          dot.classList.add('w-6', 'bg-white');
        } else {
          dot.classList.remove('w-6', 'bg-white');
          dot.classList.add('w-2.5', 'bg-white/45');
        }
      });
    }

    function startBannerAutoSlide() {
      clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        updateBannerSlide(currentSlide + 1);
      }, 3000); // Tự trượt sau đúng 3 giây
    }

    // ==================== GIỎ HÀNG HOẠT ĐỘNG THỰC TẾ ====================
    let cart = [];

    function showToast(message) {
      const box = document.getElementById('toast-box');
      box.textContent = message;
      box.classList.remove('hidden');
      clearTimeout(box._timer);
      box._timer = setTimeout(() => {
        box.classList.add('hidden');
      }, 2800);
    }

    function addToCart(productId) {
      const prod = ALL_PRODUCTS.find(p => p.id === productId);
      if (!prod) return;
      const existing = cart.find(item => item.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...prod, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${prod.name}" vào giỏ báo giá.`);
    }

    function updateCartQty(productId, delta) {
      const item = cart.find(i => i.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter(i => i.id !== productId);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const badge = document.getElementById('cart-badge');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalPrice);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-slate-400 text-xs space-y-2">
            <p>Chưa có sản phẩm nào trong giỏ hàng.</p>
            <p>Hãy chọn mẫu bảng hiệu bạn quan tâm để nhận báo giá nhanh.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex items-center gap-3 p-2.5 rounded-xl border border-slate-200 bg-white">
          <img
            src="${getDriveImg(item.driveId, 200)}"
            alt="${item.name}"
            referrerpolicy="no-referrer"
            onerror="handleImgError(this, '${item.driveId}', 'SP')"
            class="w-14 h-14 rounded-lg object-cover shrink-0 bg-slate-100"
          >
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-slate-800 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-brand-red mt-0.5">${formatVND(item.price)} <span class="text-[10px] font-normal text-slate-500">${item.unit}</span></p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function openCartDrawer() {
      document.getElementById('cart-overlay').classList.remove('hidden');
      document.getElementById('cart-drawer').classList.remove('translate-x-full');
    }

    function closeCartDrawer() {
      document.getElementById('cart-overlay').classList.add('hidden');
      document.getElementById('cart-drawer').classList.add('translate-x-full');
    }

    // ==================== MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN / TIN TỨC ====================
    function openProductModal(productId) {
      const p = ALL_PRODUCTS.find(item => item.id === productId);
      if (!p) return;
      const modal = document.getElementById('product-modal');
      const body = document.getElementById('product-modal-body');

      body.innerHTML = `
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
            <span class="absolute top-2.5 left-2.5 z-10 px-2 py-0.5 rounded bg-brand-red text-white text-xs font-bold">-${p.discount}%</span>
            <img
              src="${getDriveImg(p.driveId, 900)}"
              alt="${p.name}"
              referrerpolicy="no-referrer"
              onerror="handleImgError(this, '${p.driveId}', '${p.name.replace(/'/g, '')}')"
              class="w-full aspect-square object-cover"
            >
          </div>
          <div class="space-y-3">
            <p class="text-xs font-semibold text-brand-blue uppercase">${p.categoryTitle} • ${p.subCategory}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-brand-navy leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2">
              <span class="text-sm text-slate-400 line-through">${formatVND(p.oldPrice)}</span>
              <span class="text-xl font-extrabold text-brand-red">${formatVND(p.price)}</span>
              <span class="text-xs text-slate-500">${p.unit}</span>
            </div>
            <p class="text-[13px] text-slate-600 leading-relaxed">${p.desc}</p>
            <ul class="text-xs text-slate-600 space-y-1 bg-slate-50 p-3 rounded-lg border border-slate-200">
              <li>• Sản xuất trực tiếp tại xưởng Quảng Cáo Ngọc Huy</li>
              <li>• Miễn phí khảo sát đo đạc tại Hiệp Đức &amp; Đà Nẵng</li>
              <li>• Bảo hành kết cấu &amp; đèn LED lên đến 24 tháng</li>
            </ul>
            <div class="flex flex-wrap gap-2 pt-2">
              <button type="button" onclick="addToCart('${p.id}'); closeProductModal();"
                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-navy hover:bg-brand-blue text-white text-xs font-bold uppercase transition">
                Thêm vào giỏ hàng
              </button>
              <button type="button" onclick="closeProductModal(); prefillQuote('${p.name.replace(/'/g, '')}');"
                class="flex-1 py-2.5 px-4 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs font-bold uppercase transition">
                Yêu cầu báo giá
              </button>
            </div>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function openProjectModal(projectId) {
      const proj = PROJECTS.find(item => item.id === projectId);
      if (!proj) return;
      const modal = document.getElementById('product-modal');
      const body = document.getElementById('product-modal-body');

      body.innerHTML = `
        <div class="space-y-4">
          <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-100">
            <img
              src="${getDriveImg(proj.driveId, 1000)}"
              alt="${proj.name}"
              referrerpolicy="no-referrer"
              onerror="handleImgError(this, '${proj.driveId}', '${proj.name.replace(/'/g, '')}')"
              class="w-full max-h-[380px] object-cover"
            >
          </div>
          <div class="space-y-2">
            <p class="text-xs font-semibold text-brand-blue uppercase">${proj.categoryLabel}</p>
            <h3 class="text-lg font-extrabold text-brand-navy">${proj.name}</h3>
            <p class="text-sm text-slate-600 leading-relaxed">${proj.desc}</p>
            <div class="pt-2 flex flex-wrap gap-2">
              <button type="button" onclick="closeProductModal(); prefillQuote('Thi công giống dự án: ${proj.name.replace(/'/g, '')}');"
                class="px-5 py-2.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs font-bold uppercase transition">
                Nhận báo giá mẫu này
              </button>
              <a href="tel:0909017003" class="px-5 py-2.5 rounded-lg bg-brand-navy text-white text-xs font-bold uppercase transition">
                Gọi 0909.017.003
              </a>
            </div>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('product-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openArticleModal(articleId) {
      const art = ARTICLES.find(a => a.id === articleId);
      if (!art) return;
      const modal = document.getElementById('article-modal');
      const body = document.getElementById('article-modal-body');

      body.innerHTML = `
        <div class="space-y-4">
          <img
            src="${getDriveImg(art.driveId, 900)}"
            alt="${art.title}"
            referrerpolicy="no-referrer"
            onerror="handleImgError(this, '${art.driveId}', 'Tin tuc')"
            class="w-full max-h-[300px] object-cover rounded-xl"
          >
          <div class="flex items-center gap-3 text-xs text-slate-500">
            <span class="font-semibold text-brand-blue">${art.category}</span>
            <span>•</span>
            <span>${art.date}</span>
          </div>
          <h3 class="text-lg font-extrabold text-brand-navy leading-snug">${art.title}</h3>
          <p class="text-sm text-slate-700 leading-relaxed">${art.content}</p>
          <div class="pt-2 border-t border-slate-200 flex items-center justify-between">
            <span class="text-xs text-slate-500">Cần tư vấn thêm? Gọi 0909.017.003</span>
            <button type="button" onclick="closeArticleModal(); prefillQuote('${art.title.replace(/'/g, '')}');"
              class="px-4 py-2 rounded-lg bg-brand-navy text-white text-xs font-semibold">
              Nhận tư vấn
            </button>
          </div>
        </div>
      `;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('article-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // Điền nhanh vào form báo giá trang chủ
    function prefillQuote(text) {
      const note = document.getElementById('q-note');
      if (note) {
        note.value = `Tôi muốn nhận báo giá chi tiết cho: ${text}`;
      }
      const section = document.getElementById('form-bao-gia');
      if (section) {
        section.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
      setTimeout(() => {
        const nameInput = document.getElementById('q-name');
        if (nameInput) nameInput.focus();
      }, 450);
    }

    // ==================== TÌM KIẾM TRỰC TIẾP ====================
    function handleLiveSearch(keyword) {
      const dropdown = document.getElementById('search-results-dropdown');
      const query = keyword.trim().toLowerCase();
      if (!query) {
        dropdown.classList.add('hidden');
        return;
      }

      const matched = ALL_PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(query) ||
        p.subCategory.toLowerCase().includes(query) ||
        p.categoryTitle.toLowerCase().includes(query)
      );

      if (matched.length === 0) {
        dropdown.innerHTML = `<div class="p-3.5 text-xs text-slate-500 text-center">Không tìm thấy sản phẩm phù hợp với "${keyword}".</div>`;
      } else {
        dropdown.innerHTML = matched.slice(0, 6).map(p => `
          <button type="button" onclick="openProductModal('${p.id}'); document.getElementById('search-results-dropdown').classList.add('hidden');"
            class="w-full flex items-center gap-3 p-2.5 hover:bg-slate-50 border-b border-slate-100 text-left transition">
            <img src="${getDriveImg(p.driveId, 160)}" alt="${p.name}" referrerpolicy="no-referrer"
              onerror="handleImgError(this, '${p.driveId}', 'SP')"
              class="w-11 h-11 rounded object-cover shrink-0 bg-slate-100">
            <div class="min-w-0 flex-1">
              <p class="text-xs font-semibold text-slate-800 truncate">${p.name}</p>
              <p class="text-[11px] font-bold text-brand-red">${formatVND(p.price)} ${p.unit}</p>
            </div>
          </button>
        `).join('');
      }
      dropdown.classList.remove('hidden');
    }

    // ==================== KHỞI TẠO SỰ KIỆN KHI TẢI TRANG ====================
    document.addEventListener('DOMContentLoaded', () => {
      // 1. Render các khối nội dung
      renderCatalog('all');
      renderProjects();
      renderArticles();
      updateCartUI();

      // 2. Khởi chạy banner tự trượt 3 giây
      updateBannerSlide(0);
      startBannerAutoSlide();

      document.getElementById('banner-prev').addEventListener('click', () => {
        updateBannerSlide(currentSlide - 1);
        startBannerAutoSlide();
      });
      document.getElementById('banner-next').addEventListener('click', () => {
        updateBannerSlide(currentSlide + 1);
        startBannerAutoSlide();
      });
      document.querySelectorAll('.banner-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          updateBannerSlide(parseInt(dot.dataset.slide, 10));
          startBannerAutoSlide();
        });
      });

      // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
      let touchStartX = 0;
      const bannerEl = document.querySelector('.hero-banner-box');
      bannerEl.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].screenX;
      }, { passive: true });
      bannerEl.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].screenX - touchStartX;
        if (Math.abs(diff) > 40) {
          updateBannerSlide(diff < 0 ? currentSlide + 1 : currentSlide - 1);
          startBannerAutoSlide();
        }
      }, { passive: true });

      // 3. Sự kiện tab lọc danh mục
      document.querySelectorAll('.cat-tab-btn').forEach(btn => {
        btn.addEventListener('click', () => renderCatalog(btn.dataset.filter));
      });

      // 4. Sự kiện Mobile Drawer Menu
      const drawer = document.getElementById('mobile-drawer');
      const drawerOverlay = document.getElementById('mobile-drawer-overlay');

      function openMobileMenu() {
        drawerOverlay.classList.remove('hidden');
        setTimeout(() => drawerOverlay.classList.remove('opacity-0'), 10);
        drawer.classList.remove('-translate-x-full');
      }
      function closeMobileMenu() {
        drawerOverlay.classList.add('opacity-0');
        drawer.classList.add('-translate-x-full');
        setTimeout(() => drawerOverlay.classList.add('hidden'), 200);
      }

      document.getElementById('mobile-menu-open').addEventListener('click', openMobileMenu);
      document.getElementById('mobile-menu-close').addEventListener('click', closeMobileMenu);
      drawerOverlay.addEventListener('click', closeMobileMenu);
      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', closeMobileMenu);
      });

      // Accordion submenu trong Mobile Drawer
      document.getElementById('mobile-sub-services-btn').addEventListener('click', () => {
        const sub = document.getElementById('mobile-sub-services');
        const icon = document.getElementById('mobile-sub-services-icon');
        sub.classList.toggle('hidden');
        icon.classList.toggle('rotate-180');
      });

      // 5. Sự kiện Tìm kiếm Desktop & Mobile
      const desktopSearchInput = document.getElementById('desktop-search-input');
      desktopSearchInput.addEventListener('input', e => handleLiveSearch(e.target.value));
      document.getElementById('desktop-search-form').addEventListener('submit', e => {
        e.preventDefault();
        handleLiveSearch(desktopSearchInput.value);
      });

      document.addEventListener('click', e => {
        const dd = document.getElementById('search-results-dropdown');
        if (!e.target.closest('#desktop-search-form') && !e.target.closest('#search-results-dropdown')) {
          dd.classList.add('hidden');
        }
      });

      document.getElementById('mobile-search-toggle').addEventListener('click', () => {
        const bar = document.getElementById('mobile-search-bar');
        bar.classList.toggle('hidden');
        if (!bar.classList.contains('hidden')) {
          document.getElementById('mobile-search-input').focus();
        }
      });

      document.getElementById('mobile-search-form').addEventListener('submit', e => {
        e.preventDefault();
        const q = document.getElementById('mobile-search-input').value.trim().toLowerCase();
        if (!q) return;
        const found = ALL_PRODUCTS.find(p =>
          p.name.toLowerCase().includes(q) || p.subCategory.toLowerCase().includes(q)
        );
        if (found) {
          openProductModal(found.id);
        } else {
          showToast(`Không tìm thấy sản phẩm khớp với "${q}".`);
        }
      });

      // 6. Sự kiện Giỏ hàng
      document.getElementById('cart-open-btn').addEventListener('click', openCartDrawer);
      document.getElementById('cart-close-btn').addEventListener('click', closeCartDrawer);
      document.getElementById('cart-overlay').addEventListener('click', closeCartDrawer);
      document.getElementById('cart-checkout-btn').addEventListener('click', () => {
        if (cart.length === 0) {
          showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi báo giá.');
          return;
        }
        const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
        closeCartDrawer();
        prefillQuote(summary);
        showToast('Đã chuyển danh sách giỏ hàng xuống form yêu cầu báo giá.');
      });

      // 7. Đóng Modal sản phẩm & bài viết
      document.getElementById('product-modal-close').addEventListener('click', closeProductModal);
      document.getElementById('product-modal').addEventListener('click', e => {
        if (e.target.id === 'product-modal') closeProductModal();
      });
      document.getElementById('article-modal-close').addEventListener('click', closeArticleModal);
      document.getElementById('article-modal').addEventListener('click', e => {
        if (e.target.id === 'article-modal') closeArticleModal();
      });

      // 8. Xử lý gửi Form Yêu cầu & Báo giá (không dùng alert)
      document.getElementById('quote-form').addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('q-name').value.trim();
        const phone = document.getElementById('q-phone').value.trim();
        const feedback = document.getElementById('quote-feedback');

        if (!name || !phone) {
          feedback.className = 'p-3 rounded-lg text-xs font-medium bg-red-50 text-red-700 border border-red-200';
          feedback.textContent = 'Vui lòng nhập đầy đủ họ tên và số điện thoại liên hệ.';
          feedback.classList.remove('hidden');
          return;
        }

        feedback.className = 'p-3 rounded-lg text-xs font-medium bg-emerald-50 text-emerald-800 border border-emerald-200';
        feedback.textContent = `Cảm ơn ${name}! Quảng Cáo Ngọc Huy đã nhận yêu cầu của bạn và sẽ liên hệ qua số ${phone} trong ít phút.`;
        feedback.classList.remove('hidden');
        showToast('Đã gửi yêu cầu báo giá thành công!');
        e.target.reset();
      });
    });
  </script>
</body>
</html>

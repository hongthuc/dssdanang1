<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH CÔNG NGHỆ DSS ĐÀ NẴNG | dssdanang.com</title>
    <meta name="description" content="Công ty TNHH Công nghệ DSS Đà Nẵng (dssdanang.com) - Phân phối & thi công Camera Dahua, thiết bị an ninh giám sát, hạ tầng mạng, nhà thông minh & giải pháp chuyển đổi số tại Đà Nẵng và miền Trung.">

    <!-- Ảnh Thumbnail & Open Graph sử dụng logo trang web khi chia sẻ liên kết -->
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S=w512">
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="CÔNG TY TNHH CÔNG NGHỆ DSS ĐÀ NẴNG">
    <meta property="og:url" content="https://dssdanang.com/">
    <meta property="og:title" content="CÔNG TY TNHH CÔNG NGHỆ DSS ĐÀ NẴNG - Giải pháp An ninh, Mạng & Smart Home">
    <meta property="og:description" content="Địa chỉ: 10 Tân Trào, Phường Thanh Khê, TP Đà Nẵng | Hotline: 0948.988.112. Camera Dahua chính hãng, thiết bị mạng, kiểm soát ra vào & chuyển đổi số.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S=w1000">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S=w1000">
    <meta property="og:image:alt" content="Logo Công ty TNHH Công nghệ DSS Đà Nẵng">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH CÔNG NGHỆ DSS ĐÀ NẴNG | dssdanang.com">
    <meta name="twitter:description" content="Thiết bị An ninh Giám sát, Mạng Viễn thông, Nhà thông minh & Giải pháp Số tại Đà Nẵng.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S=w1000">

    <!-- Font Inter & Tailwind CSS -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        dss: {
                            DEFAULT: '#008C45',
                            dark: '#006B34',
                            darker: '#004F26',
                            light: '#E8F7EE',
                            mid: '#16A34A'
                        }
                    }
                }
            }
        }
    </script>

    <!-- Cấu hình CSS chuẩn Flatsome, chống tràn viền tuyệt đối và tối ưu chiều ngang 98% trên máy tính -->
    <style>
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', sans-serif;
            color: #1F2937;
            background-color: #F7F9F8;
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Khung nội dung: 100% gọn gàng trên điện thoại, 98% màn hình trên máy tính */
        .dss-wrap {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }
        @media (min-width: 1024px) {
            .dss-wrap {
                width: 98%;
                max-width: 98%;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Đường gạch chân tiêu đề phong cách Flatsome UX Builder */
        .ux-section-title {
            position: relative;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 2px solid #E5E7EB;
            padding-bottom: 10px;
            margin-bottom: 18px;
            gap: 12px;
        }
        .ux-section-title h2 {
            position: relative;
            margin: 0;
            font-weight: 700;
            text-transform: uppercase;
            color: #006B34;
        }
        .ux-section-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -12px;
            width: 100%;
            min-width: 72px;
            height: 2px;
            background-color: #008C45;
        }

        /* Menu dropdown Flatsome trên máy tính */
        .nav-item {
            position: relative;
        }
        .nav-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }
        .nav-item:hover > .nav-dropdown,
        .nav-item:focus-within > .nav-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* Thẻ sản phẩm Flatsome */
        .flatsome-card {
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-radius: 10px;
            transition: transform 0.22s ease, box-shadow 0.22s ease, border-color 0.22s ease;
        }
        .flatsome-card:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 24px -8px rgba(0, 140, 69, 0.16);
            border-color: #A7F3D0;
        }

        /* Huy hiệu giảm giá % góc trái phía trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            background-color: #DC2626;
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            line-height: 1;
            padding: 5px 7px;
            border-radius: 6px;
            box-shadow: 0 2px 6px rgba(220, 38, 38, 0.28);
        }

        /* Thanh cuộn ẩn gọn cho bộ lọc mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Hiệu ứng nổi bật cho cụm nút liên hệ Zalo - Facebook - Hotline */
        @keyframes pulse-hotline-red {
            0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.65); }
            70% { box-shadow: 0 0 0 14px rgba(220, 38, 38, 0); }
            100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
        }
        @keyframes pulse-zalo-blue {
            0% { box-shadow: 0 0 0 0 rgba(0, 104, 255, 0.55); }
            70% { box-shadow: 0 0 0 11px rgba(0, 104, 255, 0); }
            100% { box-shadow: 0 0 0 0 rgba(0, 104, 255, 0); }
        }
        @keyframes phone-shake {
            0%, 100% { transform: rotate(0deg); }
            15% { transform: rotate(-16deg); }
            30% { transform: rotate(16deg); }
            45% { transform: rotate(-12deg); }
            60% { transform: rotate(12deg); }
            75% { transform: rotate(0deg); }
        }
        .pulse-hotline {
            animation: pulse-hotline-red 1.8s infinite;
        }
        .pulse-zalo {
            animation: pulse-zalo-blue 2.2s infinite;
        }
        .icon-ring-shake {
            animation: phone-shake 1.6s ease-in-out infinite;
        }
    </style>
</head>
<body class="bg-[#F7F9F8] text-gray-800">

    <!-- ======================== HEADER CHÍNH (LOGO GỌN NHỎ, TÌM KIẾM, GIỎ HÀNG - KHÔNG CÓ NÚT GỌI NGAY) ======================== -->
    <header class="sticky top-0 z-40 bg-white shadow-sm w-full max-w-full">
        <!-- Hàng trên: Logo + Ô tìm kiếm + Giỏ hàng -->
        <div class="border-b border-gray-100">
            <div class="dss-wrap py-2 sm:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu mobile + Logo gọn nhỏ -->
                <div class="flex items-center gap-2 shrink-0">
                    <button type="button" id="mobileMenuOpenBtn" aria-label="Mở danh mục"
                        class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-gray-200 text-dss-dark hover:bg-dss-light transition">
                        <i class="fa-solid fa-bars text-base"></i>
                    </button>

                    <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group">
                        <img src="https://lh3.googleusercontent.com/d/1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S=w600"
                             alt="Logo Công ty TNHH Công nghệ DSS Đà Nẵng"
                             onerror="gdriveFallback(this, '1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S', 'DSS DA NANG')"
                             class="h-8 sm:h-10 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded">
                        <div class="hidden md:block leading-tight">
                            <div class="text-[13px] xl:text-[14px] font-extrabold text-dss-dark tracking-tight whitespace-nowrap">
                                DSS ĐÀ NẴNG
                            </div>
                            <div class="text-[11px] text-gray-500 font-medium whitespace-nowrap">
                                dssdanang.com
                            </div>
                        </div>
                    </a>
                </div>

                <!-- Thanh tìm kiếm sản phẩm ở hàng trên -->
                <form id="headerSearchForm" class="flex-1 max-w-2xl flex items-center">
                    <div class="relative w-full flex items-center">
                        <input type="text" id="headerSearchInput"
                               placeholder="Tìm camera Dahua, đầu ghi, switch PoE, khóa thông minh..."
                               class="w-full h-9 sm:h-10 pl-3 pr-10 text-xs sm:text-sm bg-gray-50 border border-gray-200 rounded-l-lg focus:outline-none focus:border-dss focus:bg-white transition">
                        <button type="submit" aria-label="Tìm kiếm"
                                class="h-9 sm:h-10 px-3 sm:px-4 bg-dss hover:bg-dss-dark text-white rounded-r-lg transition flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-magnifying-glass text-xs sm:text-sm"></i>
                            <span class="hidden sm:inline ml-1.5 text-xs font-semibold">Tìm kiếm</span>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng ở hàng trên -->
                <div class="flex items-center shrink-0">
                    <button type="button" id="openCartBtn"
                            class="relative inline-flex items-center gap-1.5 h-9 sm:h-10 px-2.5 sm:px-3.5 rounded-lg bg-dss-light hover:bg-dss text-dss-dark hover:text-white border border-dss/20 transition font-semibold text-xs sm:text-sm">
                        <i class="fa-solid fa-cart-shopping text-sm sm:text-base"></i>
                        <span class="hidden sm:inline whitespace-nowrap">Giỏ hàng</span>
                        <span id="cartCountBadge"
                              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold bg-red-600 text-white rounded-full">
                            0
                        </span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Hàng dưới (Máy tính): Thanh danh mục 1 hàng chữ nhỏ gọn, viết liền không xuống dòng -->
        <nav class="hidden lg:block bg-dss text-white w-full">
            <div class="dss-wrap">
                <ul class="flex items-center justify-between flex-nowrap m-0 p-0 list-none">
                    <li class="nav-item">
                        <a href="#trang-chu" class="block py-2.5 px-2.5 xl:px-3.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-dss-dark transition">
                            Trang chủ
                        </a>
                    </li>

                    <li class="nav-item">
                        <a href="#gioi-thieu" class="flex items-center gap-1 py-2.5 px-2.5 xl:px-3.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-dss-dark transition">
                            <span>Giới thiệu</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-64 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-100 py-1.5 z-50">
                            <a href="#gioi-thieu-tong-quan" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark transition">Tổng quan về DSS Đà Nẵng</a>
                            <a href="#tam-nhin-su-menh" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark transition">Tầm nhìn – Sứ mệnh – Giá trị cốt lõi</a>
                            <a href="#nang-luc-trien-khai" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark transition">Năng lực triển khai & Hồ sơ năng lực</a>
                        </div>
                    </li>

                    <li class="nav-item">
                        <a href="#san-pham" class="flex items-center gap-1 py-2.5 px-2.5 xl:px-3.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-dss-dark transition">
                            <span>Sản phẩm</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <!-- Mega Menu Sản Phẩm gọn đẹp trên máy tính -->
                        <div class="nav-dropdown absolute left-1/2 -translate-x-1/2 top-full w-[860px] max-w-[94vw] bg-white text-gray-800 rounded-b-xl shadow-2xl border border-gray-100 p-5 z-50">
                            <div class="grid grid-cols-3 gap-5">
                                <div>
                                    <button type="button" onclick="selectCategoryAndScroll('an-ninh')" class="text-left text-[13px] font-bold text-dss-dark uppercase mb-2 hover:underline">
                                        1. Thiết bị An ninh & Giám sát
                                    </button>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('an-ninh', 'Camera giám sát')" class="hover:text-dss block">• Camera giám sát (IP, Wifi, AI, PTZ, HDCVI)</a></li>
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('an-ninh', 'Đầu ghi hình & Lưu trữ')" class="hover:text-dss block">• Đầu ghi hình NVR/DVR, Ổ cứng & Thẻ nhớ</a></li>
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('an-ninh', 'Kiểm soát ra vào & Chấm công')" class="hover:text-dss block">• Khóa thông minh, Chấm công & Kiểm soát cổng</a></li>
                                    </ul>
                                    <button type="button" onclick="selectCategoryAndScroll('linh-kien')" class="text-left text-[13px] font-bold text-dss-dark uppercase mt-4 mb-2 hover:underline">
                                        5. Linh kiện, Phụ kiện & Hỗ trợ
                                    </button>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('linh-kien')" class="hover:text-dss block">• Nguồn, Chân đế, Hộp kỹ thuật, UPS</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <button type="button" onclick="selectCategoryAndScroll('mang')" class="text-left text-[13px] font-bold text-dss-dark uppercase mb-2 hover:underline">
                                        2. Thiết bị Mạng & Viễn thông
                                    </button>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('mang', 'Định tuyến & Chuyển mạch')" class="hover:text-dss block">• Router, Firewall, Switch PoE & Gigabit</a></li>
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('mang', 'Wifi & Kết nối không dây')" class="hover:text-dss block">• Wifi doanh nghiệp & Wireless Bridge PtP</a></li>
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('mang', 'Vật tư & Hạ tầng cáp')" class="hover:text-dss block">• Cáp mạng Cat5e/Cat6, Tủ rack & Tủ đầu ghi</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <button type="button" onclick="selectCategoryAndScroll('thong-minh')" class="text-left text-[13px] font-bold text-dss-dark uppercase mb-2 hover:underline">
                                        3. Thiết bị Thông minh
                                    </button>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('thong-minh', 'Nhà thông minh')" class="hover:text-dss block">• Chuông cửa Wifi, Cảm biến, Alarm Hub</a></li>
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('thong-minh', 'Văn phòng thông minh')" class="hover:text-dss block">• Màn hình tương tác 4K & Webcam hội nghị</a></li>
                                    </ul>
                                    <button type="button" onclick="selectCategoryAndScroll('phan-mem')" class="text-left text-[13px] font-bold text-dss-dark uppercase mt-4 mb-2 hover:underline">
                                        4. Phần mềm & Giải pháp Số
                                    </button>
                                    <ul class="space-y-1.5 text-[12.5px] text-gray-600">
                                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('phan-mem')" class="hover:text-dss block">• Phần mềm bán hàng, Nhân sự, Website & API</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>

                    <li class="nav-item">
                        <a href="#giai-phap" class="flex items-center gap-1 py-2.5 px-2.5 xl:px-3.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-dss-dark transition">
                            <span>Giải pháp</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-72 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-100 py-1.5 z-50">
                            <a href="#giai-phap" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark">Chuyển đổi số cho Doanh nghiệp</a>
                            <a href="#giai-phap" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark">Nhà thông minh & Tòa nhà thông minh</a>
                            <a href="#giai-phap" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark">An ninh – Giám sát & Kiểm soát ra vào</a>
                            <a href="#giai-phap" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark">Hạ tầng mạng, Máy chủ & Lưu trữ</a>
                        </div>
                    </li>

                    <li class="nav-item">
                        <a href="#dich-vu" class="flex items-center gap-1 py-2.5 px-2.5 xl:px-3.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-dss-dark transition">
                            <span>Dịch vụ</span>
                            <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
                        </a>
                        <div class="nav-dropdown absolute left-0 top-full w-72 bg-white text-gray-800 rounded-b-lg shadow-xl border border-gray-100 py-1.5 z-50">
                            <a href="#dich-vu" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark">Tư vấn, thiết kế & thi công hệ thống</a>
                            <a href="#dich-vu" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark">Lắp đặt, cấu hình & tích hợp thiết bị</a>
                            <a href="#dich-vu" class="block px-4 py-2 text-[13px] hover:bg-dss-light hover:text-dss-dark">Bảo trì, sửa chữa & Hỗ trợ kỹ thuật</a>
                        </div>
                    </li>

                    <li class="nav-item">
                        <a href="#du-an" class="block py-2.5 px-2.5 xl:px-3.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-dss-dark transition">
                            Dự án / Khách hàng
                        </a>
                    </li>

                    <li class="nav-item">
                        <a href="#tin-tuc" class="block py-2.5 px-2.5 xl:px-3.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-dss-dark transition">
                            Tin tức / Kiến thức
                        </a>
                    </li>

                    <li class="nav-item">
                        <a href="#lien-he" class="block py-2.5 px-2.5 xl:px-3.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-dss-dark transition">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn ngang gọn nhẹ trên điện thoại -->
        <div class="lg:hidden bg-dss text-white w-full overflow-x-auto no-scrollbar">
            <div class="flex items-center px-2 py-1.5 gap-1 whitespace-nowrap">
                <a href="#trang-chu" class="px-2.5 py-1 text-[11.5px] font-semibold rounded hover:bg-dss-dark">Trang chủ</a>
                <a href="#gioi-thieu" class="px-2.5 py-1 text-[11.5px] font-semibold rounded hover:bg-dss-dark">Giới thiệu</a>
                <a href="#san-pham" class="px-2.5 py-1 text-[11.5px] font-semibold rounded hover:bg-dss-dark">Sản phẩm</a>
                <a href="#giai-phap" class="px-2.5 py-1 text-[11.5px] font-semibold rounded hover:bg-dss-dark">Giải pháp</a>
                <a href="#dich-vu" class="px-2.5 py-1 text-[11.5px] font-semibold rounded hover:bg-dss-dark">Dịch vụ</a>
                <a href="#du-an" class="px-2.5 py-1 text-[11.5px] font-semibold rounded hover:bg-dss-dark">Dự án</a>
                <a href="#tin-tuc" class="px-2.5 py-1 text-[11.5px] font-semibold rounded hover:bg-dss-dark">Tin tức</a>
                <a href="#lien-he" class="px-2.5 py-1 text-[11.5px] font-semibold rounded hover:bg-dss-dark">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ======================== MENU TRƯỢT MOBILE (DRAWER) ======================== -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 h-full w-[78%] max-w-[290px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-3 py-2.5 border-b border-gray-100 bg-dss-light">
            <div class="flex items-center gap-2">
                <img src="https://lh3.googleusercontent.com/d/1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S=w400"
                     alt="Logo DSS"
                     onerror="gdriveFallback(this, '1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S', 'DSS')"
                     class="h-7 w-auto object-contain">
                <span class="text-xs font-extrabold text-dss-dark uppercase">DSS ĐÀ NẴNG</span>
            </div>
            <button type="button" id="mobileMenuCloseBtn" aria-label="Đóng menu"
                    class="w-7 h-7 rounded-lg bg-white text-gray-600 flex items-center justify-center shadow-sm">
                <i class="fa-solid fa-xmark text-sm"></i>
            </button>
        </div>

        <!-- Danh mục mobile gọn nhẹ, không đánh số La Mã -->
        <div class="flex-1 overflow-y-auto px-2.5 py-2 space-y-0.5 text-[13px]">
            <a href="#trang-chu" onclick="closeMobileMenu()" class="flex items-center gap-2 px-2.5 py-1.5 rounded-lg font-semibold text-gray-800 hover:bg-dss-light hover:text-dss-dark">
                <i class="fa-solid fa-house text-[11px] text-dss w-4 text-center"></i>
                <span>Trang chủ</span>
            </a>
            <a href="#gioi-thieu" onclick="closeMobileMenu()" class="flex items-center gap-2 px-2.5 py-1.5 rounded-lg font-semibold text-gray-800 hover:bg-dss-light hover:text-dss-dark">
                <i class="fa-solid fa-building text-[11px] text-dss w-4 text-center"></i>
                <span>Giới thiệu</span>
            </a>

            <div class="border-y border-gray-100 py-1.5 my-1">
                <div class="px-2.5 py-1 text-[11px] font-bold uppercase tracking-wide text-dss-dark flex items-center gap-1.5">
                    <i class="fa-solid fa-layer-group text-[10px]"></i>
                    <span>Danh mục sản phẩm</span>
                </div>
                <div class="space-y-0.5 pl-2">
                    <button type="button" onclick="selectCategoryAndScroll('all'); closeMobileMenu();" class="w-full text-left px-2.5 py-1.5 text-[12px] text-gray-700 hover:bg-dss-light hover:text-dss-dark rounded-md">Tất cả sản phẩm</button>
                    <button type="button" onclick="selectCategoryAndScroll('an-ninh'); closeMobileMenu();" class="w-full text-left px-2.5 py-1.5 text-[12px] text-gray-700 hover:bg-dss-light hover:text-dss-dark rounded-md">Thiết bị An ninh & Giám sát</button>
                    <button type="button" onclick="selectCategoryAndScroll('mang'); closeMobileMenu();" class="w-full text-left px-2.5 py-1.5 text-[12px] text-gray-700 hover:bg-dss-light hover:text-dss-dark rounded-md">Thiết bị Mạng & Viễn thông</button>
                    <button type="button" onclick="selectCategoryAndScroll('thong-minh'); closeMobileMenu();" class="w-full text-left px-2.5 py-1.5 text-[12px] text-gray-700 hover:bg-dss-light hover:text-dss-dark rounded-md">Thiết bị Thông minh (Smart Home)</button>
                    <button type="button" onclick="selectCategoryAndScroll('phan-mem'); closeMobileMenu();" class="w-full text-left px-2.5 py-1.5 text-[12px] text-gray-700 hover:bg-dss-light hover:text-dss-dark rounded-md">Phần mềm & Giải pháp Số</button>
                    <button type="button" onclick="selectCategoryAndScroll('linh-kien'); closeMobileMenu();" class="w-full text-left px-2.5 py-1.5 text-[12px] text-gray-700 hover:bg-dss-light hover:text-dss-dark rounded-md">Linh kiện, Phụ kiện & Hỗ trợ</button>
                </div>
            </div>

            <a href="#giai-phap" onclick="closeMobileMenu()" class="flex items-center gap-2 px-2.5 py-1.5 rounded-lg font-semibold text-gray-800 hover:bg-dss-light hover:text-dss-dark">
                <i class="fa-solid fa-lightbulb text-[11px] text-dss w-4 text-center"></i>
                <span>Giải pháp</span>
            </a>
            <a href="#dich-vu" onclick="closeMobileMenu()" class="flex items-center gap-2 px-2.5 py-1.5 rounded-lg font-semibold text-gray-800 hover:bg-dss-light hover:text-dss-dark">
                <i class="fa-solid fa-screwdriver-wrench text-[11px] text-dss w-4 text-center"></i>
                <span>Dịch vụ</span>
            </a>
            <a href="#du-an" onclick="closeMobileMenu()" class="flex items-center gap-2 px-2.5 py-1.5 rounded-lg font-semibold text-gray-800 hover:bg-dss-light hover:text-dss-dark">
                <i class="fa-solid fa-briefcase text-[11px] text-dss w-4 text-center"></i>
                <span>Dự án / Khách hàng</span>
            </a>
            <a href="#tin-tuc" onclick="closeMobileMenu()" class="flex items-center gap-2 px-2.5 py-1.5 rounded-lg font-semibold text-gray-800 hover:bg-dss-light hover:text-dss-dark">
                <i class="fa-solid fa-newspaper text-[11px] text-dss w-4 text-center"></i>
                <span>Tin tức / Kiến thức</span>
            </a>
            <a href="#lien-he" onclick="closeMobileMenu()" class="flex items-center gap-2 px-2.5 py-1.5 rounded-lg font-semibold text-gray-800 hover:bg-dss-light hover:text-dss-dark">
                <i class="fa-solid fa-headset text-[11px] text-dss w-4 text-center"></i>
                <span>Liên hệ & Báo giá</span>
            </a>
        </div>

        <div class="px-3 py-2 border-t border-gray-100 bg-gray-50 text-[11.5px] text-gray-600 space-y-0.5">
            <div><i class="fa-solid fa-location-dot text-dss mr-1.5"></i>10 Tân Trào, P. Thanh Khê, TP Đà Nẵng</div>
            <div><i class="fa-solid fa-phone text-dss mr-1.5"></i>Hotline: <strong class="text-dss-dark">0948.988.112</strong></div>
        </div>
    </aside>

    <!-- ======================== PHẦN I: TRANG CHỦ - BANNER SLIDER TỰ TRƯỢT 3 GIÂY (HIỂN THỊ ĐẦY ĐỦ 100% KHÔNG CẮT CHỮ) ======================== -->
    <main id="trang-chu" class="w-full max-w-full overflow-x-hidden">
        <section class="pt-2.5 sm:pt-3 pb-4">
            <div class="dss-wrap">
                <div id="heroSlider" class="relative w-full overflow-hidden rounded-xl shadow-sm bg-white border border-gray-100">
                    <!-- Khu vực ảnh trượt hiển thị trọn vẹn khung hình gốc trên cả máy tính và điện thoại -->
                    <div class="relative w-full overflow-hidden bg-white">
                        <div id="sliderTrack" class="flex items-center transition-transform duration-700 ease-in-out">
                            <!-- Slide 1 -->
                            <div class="min-w-full flex items-center justify-center bg-white">
                                <img src="https://lh3.googleusercontent.com/d/1N2HRAMdYyRNMHI6FPA21V9AKcOjqtWMI=w1800"
                                     alt="Banner DSS Đà Nẵng 1"
                                     onerror="gdriveFallback(this, '1N2HRAMdYyRNMHI6FPA21V9AKcOjqtWMI', 'DSS DA NANG - GIAI PHAP AN NINH')"
                                     class="w-full h-auto max-h-[540px] object-contain block mx-auto">
                            </div>
                            <!-- Slide 2 -->
                            <div class="min-w-full flex items-center justify-center bg-white">
                                <img src="https://lh3.googleusercontent.com/d/1f42DoWtwS5Yfef9W_Jk5QBKo_EY9OvZv=w1800"
                                     alt="Banner DSS Đà Nẵng 2"
                                     onerror="gdriveFallback(this, '1f42DoWtwS5Yfef9W_Jk5QBKo_EY9OvZv', 'DAHUA CHINH HANG TAI DA NANG')"
                                     class="w-full h-auto max-h-[540px] object-contain block mx-auto">
                            </div>
                        </div>

                        <!-- Nút điều hướng trái / phải tinh gọn -->
                        <button type="button" id="prevSlideBtn" aria-label="Slide trước"
                                class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-dss text-white flex items-center justify-center transition z-10">
                            <i class="fa-solid fa-chevron-left text-[11px] sm:text-sm"></i>
                        </button>
                        <button type="button" id="nextSlideBtn" aria-label="Slide tiếp theo"
                                class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-9 sm:h-9 rounded-full bg-black/35 hover:bg-dss text-white flex items-center justify-center transition z-10">
                            <i class="fa-solid fa-chevron-right text-[11px] sm:text-sm"></i>
                        </button>
                    </div>

                    <!-- Thanh chấm chỉ báo đặt gọn phía dưới ảnh để không che chữ chân banner -->
                    <div class="py-2 bg-white border-t border-gray-100 flex items-center justify-center gap-2">
                        <button type="button" onclick="goToSlide(0)" class="slider-dot w-6 h-2 rounded-full bg-dss transition-all" aria-label="Banner 1"></button>
                        <button type="button" onclick="goToSlide(1)" class="slider-dot w-2 h-2 rounded-full bg-gray-300 hover:bg-gray-400 transition-all" aria-label="Banner 2"></button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ======================== PHẦN III: DANH MỤC SẢN PHẨM (CHUẨN FLATSOME, 2 CỘT MOBILE, GIẢM GIÁ % GÓC TRÁI TRÊN) ======================== -->
        <section id="san-pham" class="py-5 sm:py-7">
            <div class="dss-wrap">
                <!-- Tiêu đề & Thanh chọn danh mục trang chủ chữ nhỏ gọn, 1 hàng liền trên máy tính -->
                <div class="ux-section-title flex-col md:flex-row md:items-end">
                    <h2 class="text-base sm:text-lg lg:text-xl">Sản phẩm nổi bật</h2>
                    <div class="w-full md:w-auto overflow-x-auto no-scrollbar pt-1 md:pt-0">
                        <div id="categoryFilterBar" class="flex items-center md:flex-wrap lg:flex-nowrap gap-1.5 sm:gap-2">
                            <button type="button" data-cat="all" class="cat-btn active-cat px-2.5 sm:px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap transition bg-dss text-white">
                                Tất cả
                            </button>
                            <button type="button" data-cat="an-ninh" class="cat-btn px-2.5 sm:px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap transition bg-white text-gray-700 border border-gray-200 hover:border-dss hover:text-dss">
                                An ninh & Giám sát
                            </button>
                            <button type="button" data-cat="mang" class="cat-btn px-2.5 sm:px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap transition bg-white text-gray-700 border border-gray-200 hover:border-dss hover:text-dss">
                                Mạng & Viễn thông
                            </button>
                            <button type="button" data-cat="thong-minh" class="cat-btn px-2.5 sm:px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap transition bg-white text-gray-700 border border-gray-200 hover:border-dss hover:text-dss">
                                Thiết bị Thông minh
                            </button>
                            <button type="button" data-cat="phan-mem" class="cat-btn px-2.5 sm:px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap transition bg-white text-gray-700 border border-gray-200 hover:border-dss hover:text-dss">
                                Phần mềm & Số hóa
                            </button>
                            <button type="button" data-cat="linh-kien" class="cat-btn px-2.5 sm:px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap transition bg-white text-gray-700 border border-gray-200 hover:border-dss hover:text-dss">
                                Linh kiện & Phụ kiện
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Thanh lọc danh mục con & trạng thái tìm kiếm -->
                <div id="subCategoryBar" class="hidden mb-4 flex flex-wrap items-center gap-1.5"></div>
                <div id="searchStatusBar" class="hidden mb-4 flex items-center justify-between bg-dss-light border border-dss/20 text-dss-dark px-3.5 py-2 rounded-lg text-xs sm:text-sm">
                    <span id="searchStatusText"></span>
                    <button type="button" onclick="resetFilters()" class="font-semibold underline hover:text-dss-darker ml-3">Xem tất cả</button>
                </div>

                <!-- Lưới hiển thị sản phẩm: 2 cột trên điện thoại, 3-5 cột trên máy tính -->
                <div id="productGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 xl:grid-cols-5 gap-2.5 sm:gap-4">
                    <!-- Sản phẩm được render từ JavaScript -->
                </div>
            </div>
        </section>

        <!-- ======================== PHẦN IV: GIẢI PHÁP CÔNG NGHỆ ======================== -->
        <section id="giai-phap" class="py-6 sm:py-8 bg-white border-y border-gray-100">
            <div class="dss-wrap">
                <div class="ux-section-title">
                    <h2 class="text-base sm:text-lg lg:text-xl">Giải pháp chuyên sâu</h2>
                    <a href="#bao-gia-nhanh" class="text-xs sm:text-sm font-semibold text-dss hover:underline whitespace-nowrap">Tư vấn giải pháp &rarr;</a>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 sm:gap-4">
                    <!-- Giải pháp 1 -->
                    <article class="flatsome-card overflow-hidden flex flex-col">
                        <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                            <img src="https://lh3.googleusercontent.com/d/1A5Kf4gl6A5KKqAKOTTWLiUJgLPQ8S_ps=w800"
                                 alt="Giải pháp Chuyển đổi số cho Doanh nghiệp"
                                 onerror="gdriveFallback(this, '1A5Kf4gl6A5KKqAKOTTWLiUJgLPQ8S_ps', 'CHUYEN DOI SO')"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <h3 class="text-sm font-bold text-gray-900 leading-snug mb-1.5">Giải pháp Chuyển đổi số cho Doanh nghiệp</h3>
                                <p class="text-xs text-gray-600 leading-relaxed">Số hóa quy trình bán hàng, quản lý kho, chấm công nhân sự và tích hợp nền tảng quản trị tập trung cho doanh nghiệp SME.</p>
                            </div>
                            <a href="#bao-gia-nhanh" onclick="prefillQuote('Giải pháp Chuyển đổi số cho Doanh nghiệp')"
                               class="mt-3 inline-flex items-center text-xs font-semibold text-dss hover:text-dss-dark">
                                Nhận tư vấn chi tiết <i class="fa-solid fa-arrow-right ml-1.5 text-[10px]"></i>
                            </a>
                        </div>
                    </article>

                    <!-- Giải pháp 2 -->
                    <article class="flatsome-card overflow-hidden flex flex-col">
                        <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                            <img src="https://lh3.googleusercontent.com/d/1FEsfbVwftArYKr7vI2MbMz56O4RCuFsP=w800"
                                 alt="Giải pháp Nhà thông minh & Tòa nhà thông minh"
                                 onerror="gdriveFallback(this, '1FEsfbVwftArYKr7vI2MbMz56O4RCuFsP', 'SMART HOME')"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <h3 class="text-sm font-bold text-gray-900 leading-snug mb-1.5">Giải pháp Nhà thông minh (Smart Home) & Tòa nhà thông minh</h3>
                                <p class="text-xs text-gray-600 leading-relaxed">Đồng bộ chuông cửa màn hình, khóa điện tử, cảm biến báo động không dây và trung tâm điều khiển thông minh trên điện thoại.</p>
                            </div>
                            <a href="#bao-gia-nhanh" onclick="prefillQuote('Giải pháp Nhà thông minh & Tòa nhà thông minh')"
                               class="mt-3 inline-flex items-center text-xs font-semibold text-dss hover:text-dss-dark">
                                Nhận tư vấn chi tiết <i class="fa-solid fa-arrow-right ml-1.5 text-[10px]"></i>
                            </a>
                        </div>
                    </article>

                    <!-- Giải pháp 3 -->
                    <article class="flatsome-card overflow-hidden flex flex-col">
                        <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                            <img src="https://lh3.googleusercontent.com/d/1g_io_D8fBebzBS3BKHG6M9_Hx2yPVw2B=w800"
                                 alt="Giải pháp An ninh Giám sát & Kiểm soát ra vào"
                                 onerror="gdriveFallback(this, '1g_io_D8fBebzBS3BKHG6M9_Hx2yPVw2B', 'AN NINH GIAM SAT')"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <h3 class="text-sm font-bold text-gray-900 leading-snug mb-1.5">Giải pháp An ninh – Giám sát & Kiểm soát ra vào</h3>
                                <p class="text-xs text-gray-600 leading-relaxed">Triển khai camera AI WizSense nhận diện khuôn mặt, bảo vệ chu vi, kiểm soát cổng và bãi giữ xe thông minh 24/7.</p>
                            </div>
                            <a href="#bao-gia-nhanh" onclick="prefillQuote('Giải pháp An ninh – Giám sát & Kiểm soát ra vào')"
                               class="mt-3 inline-flex items-center text-xs font-semibold text-dss hover:text-dss-dark">
                                Nhận tư vấn chi tiết <i class="fa-solid fa-arrow-right ml-1.5 text-[10px]"></i>
                            </a>
                        </div>
                    </article>

                    <!-- Giải pháp 4 -->
                    <article class="flatsome-card overflow-hidden flex flex-col">
                        <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
                            <img src="https://lh3.googleusercontent.com/d/1QmGrNntsJTnU6HoLBYi4-gFfrApVYh8q=w800"
                                 alt="Giải pháp Hạ tầng mạng, Máy chủ & Lưu trữ"
                                 onerror="gdriveFallback(this, '1QmGrNntsJTnU6HoLBYi4-gFfrApVYh8q', 'HA TANG MANG')"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <h3 class="text-sm font-bold text-gray-900 leading-snug mb-1.5">Giải pháp Hạ tầng mạng, Máy chủ & Lưu trữ</h3>
                                <p class="text-xs text-gray-600 leading-relaxed">Thiết kế mạng LAN/Wifi chịu tải cao, truyền dẫn cầu nối không dây PtP/PtMP và hệ thống lưu trữ NVR/NAS bảo mật tối ưu.</p>
                            </div>
                            <a href="#bao-gia-nhanh" onclick="prefillQuote('Giải pháp Hạ tầng mạng, Máy chủ & Lưu trữ')"
                               class="mt-3 inline-flex items-center text-xs font-semibold text-dss hover:text-dss-dark">
                                Nhận tư vấn chi tiết <i class="fa-solid fa-arrow-right ml-1.5 text-[10px]"></i>
                            </a>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ======================== PHẦN V: DỊCH VỤ KỸ THUẬT TẠI ĐÀ NẴNG & MIỀN TRUNG ======================== -->
        <section id="dich-vu" class="py-6 sm:py-8">
            <div class="dss-wrap">
                <div class="ux-section-title">
                    <h2 class="text-base sm:text-lg lg:text-xl">Dịch vụ triển khai & Kỹ thuật</h2>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                    <!-- Dịch vụ 1 -->
                    <article class="flatsome-card overflow-hidden flex flex-col">
                        <div class="aspect-[16/9] bg-gray-100 overflow-hidden">
                            <img src="https://lh3.googleusercontent.com/d/1mJc_YGyPtkA3LvIpeIy12o6V6gvnPSYo=w800"
                                 alt="Tư vấn, thiết kế và thi công hệ thống"
                                 onerror="gdriveFallback(this, '1mJc_YGyPtkA3LvIpeIy12o6V6gvnPSYo', 'TU VAN THIET KE')"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-dss-dark mb-1.5">Tư vấn, thiết kế và thi công hệ thống</h3>
                                <p class="text-xs sm:text-[13px] text-gray-600 leading-relaxed">Khảo sát thực tế tận nơi miễn phí, lập bản vẽ sơ đồ nguyên lý, bóc tách vật tư minh bạch và thi công chuẩn thẩm mỹ cho nhà ở, văn phòng, nhà xưởng.</p>
                            </div>
                            <button type="button" onclick="prefillQuote('Dịch vụ Tư vấn, thiết kế và thi công hệ thống')"
                                    class="mt-3.5 w-full py-2 rounded-lg bg-dss-light hover:bg-dss text-dss-dark hover:text-white text-xs font-semibold transition">
                                Đăng ký khảo sát miễn phí
                            </button>
                        </div>
                    </article>

                    <!-- Dịch vụ 2 -->
                    <article class="flatsome-card overflow-hidden flex flex-col">
                        <div class="aspect-[16/9] bg-gray-100 overflow-hidden">
                            <img src="https://lh3.googleusercontent.com/d/17edspi8Bad_Vjv1BxHMXEbhoBKE6WWg1=w800"
                                 alt="Lắp đặt, cấu hình và tích hợp thiết bị"
                                 onerror="gdriveFallback(this, '17edspi8Bad_Vjv1BxHMXEbhoBKE6WWg1', 'LAP DAT CAU HINH')"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-dss-dark mb-1.5">Lắp đặt, cấu hình và tích hợp thiết bị</h3>
                                <p class="text-xs sm:text-[13px] text-gray-600 leading-relaxed">Lắp đặt trọn gói camera Dahua, cấu hình VLAN, cân bằng tải mạng, tích hợp phần mềm chấm công, khóa thông minh và hướng dẫn vận hành chi tiết.</p>
                            </div>
                            <button type="button" onclick="prefillQuote('Dịch vụ Lắp đặt, cấu hình và tích hợp thiết bị')"
                                    class="mt-3.5 w-full py-2 rounded-lg bg-dss-light hover:bg-dss text-dss-dark hover:text-white text-xs font-semibold transition">
                                Đặt lịch lắp đặt
                            </button>
                        </div>
                    </article>

                    <!-- Dịch vụ 3 -->
                    <article class="flatsome-card overflow-hidden flex flex-col">
                        <div class="aspect-[16/9] bg-gray-100 overflow-hidden">
                            <img src="https://lh3.googleusercontent.com/d/1M7mqC_LZbrpG9CH_nazHM2j72bbg7hBH=w800"
                                 alt="Bảo trì, sửa chữa & Hỗ trợ kỹ thuật tại Đà Nẵng và khu vực miền Trung"
                                 onerror="gdriveFallback(this, '1M7mqC_LZbrpG9CH_nazHM2j72bbg7hBH', 'BAO TRI HO TRO')"
                                 class="w-full h-full object-cover hover:scale-105 transition duration-500">
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between">
                            <div>
                                <h3 class="text-sm sm:text-base font-bold text-dss-dark mb-1.5">Bảo trì, sửa chữa & Hỗ trợ kỹ thuật tại Đà Nẵng và khu vực miền Trung</h3>
                                <p class="text-xs sm:text-[13px] text-gray-600 leading-relaxed">Bảo hành chính hãng DSS/Dahua, bảo trì định kỳ hệ thống camera – mạng – kiểm soát ra vào, xử lý sự cố nhanh chóng tại Đà Nẵng, Quảng Nam, Huế và miền Trung.</p>
                            </div>
                            <button type="button" onclick="prefillQuote('Dịch vụ Bảo trì, sửa chữa & Hỗ trợ kỹ thuật')"
                                    class="mt-3.5 w-full py-2 rounded-lg bg-dss-light hover:bg-dss text-dss-dark hover:text-white text-xs font-semibold transition">
                                Yêu cầu hỗ trợ kỹ thuật
                            </button>
                        </div>
                    </article>
                </div>
            </div>
        </section>

        <!-- ======================== PHẦN II: GIỚI THIỆU CÔNG TY TNHH CÔNG NGHỆ DSS ĐÀ NẴNG ======================== -->
        <section id="gioi-thieu" class="py-6 sm:py-8 bg-white border-y border-gray-100">
            <div class="dss-wrap">
                <div class="ux-section-title">
                    <h2 class="text-base sm:text-lg lg:text-xl">Về Công ty TNHH Công nghệ DSS Đà Nẵng</h2>
                </div>

                <!-- Tổng quan -->
                <div id="gioi-thieu-tong-quan" class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-center mb-6">
                    <div class="lg:col-span-7 space-y-3">
                        <h3 class="text-base sm:text-lg font-bold text-gray-900">
                            Đơn vị tiên phong cung cấp Thiết bị An ninh, Hạ tầng Mạng & Giải pháp Công nghệ tại Đà Nẵng
                        </h3>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                            <strong>Công ty TNHH Công nghệ DSS Đà Nẵng</strong> (MST: 0401874904, trụ sở tại 10 Tân Trào, Phường Thanh Khê, TP Đà Nẵng) là đơn vị chuyên phân phối chính hãng các dòng thiết bị an ninh giám sát <strong>Dahua Technology</strong>, hệ thống kiểm soát ra vào, thiết bị mạng viễn thông, nhà thông minh và giải pháp chuyển đổi số cho doanh nghiệp tại Đà Nẵng cùng khu vực miền Trung – Tây Nguyên.
                        </p>
                        <p class="text-xs sm:text-sm text-gray-600 leading-relaxed">
                            Kế thừa nền tảng kỹ thuật vững chắc từ hệ sinh thái cộng đồng IT/CCTV DSS Việt Nam, chúng tôi cam kết mang đến sản phẩm chính hãng đầy đủ CO/CQ, chính sách bảo hành minh bạch và đội ngũ kỹ sư giàu kinh nghiệm luôn đồng hành cùng đại lý và khách hàng dự án.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                            <div class="bg-dss-light rounded-lg p-3 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-dss-dark">8+</div>
                                <div class="text-[11px] text-gray-600 font-medium">Năm phát triển</div>
                            </div>
                            <div class="bg-dss-light rounded-lg p-3 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-dss-dark">1.500+</div>
                                <div class="text-[11px] text-gray-600 font-medium">Công trình hoàn thiện</div>
                            </div>
                            <div class="bg-dss-light rounded-lg p-3 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-dss-dark">100%</div>
                                <div class="text-[11px] text-gray-600 font-medium">Hàng chính hãng</div>
                            </div>
                            <div class="bg-dss-light rounded-lg p-3 text-center">
                                <div class="text-lg sm:text-xl font-extrabold text-dss-dark">24/7</div>
                                <div class="text-[11px] text-gray-600 font-medium">Hỗ trợ kỹ thuật</div>
                            </div>
                        </div>
                    </div>

                    <div id="nang-luc-trien-khai" class="lg:col-span-5 bg-[#F7F9F8] border border-gray-200 rounded-xl p-4 sm:p-5 space-y-3">
                        <h4 class="text-sm font-bold text-dss-dark uppercase border-b border-gray-200 pb-2">
                            Năng lực triển khai & Hồ sơ năng lực
                        </h4>
                        <ul class="space-y-2.5 text-xs sm:text-[13px] text-gray-700">
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-dss mt-0.5 shrink-0"></i>
                                <span><strong>Đội ngũ kỹ sư chuyên sâu:</strong> Chứng chỉ kỹ thuật Dahua, mạng doanh nghiệp, thi công điện nhẹ ELV chuẩn quốc tế.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-dss mt-0.5 shrink-0"></i>
                                <span><strong>Kho hàng sẵn có tại Đà Nẵng:</strong> Đáp ứng nhanh tiến độ cho các dự án khách sạn, trường học, nhà máy, KCN.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-dss mt-0.5 shrink-0"></i>
                                <span><strong>Quy trình bảo hành chuyên nghiệp:</strong> Tiếp nhận và hỗ trợ kỹ thuật trực tiếp tại trung tâm 10 Tân Trào, Thanh Khê.</span>
                            </li>
                            <li class="flex items-start gap-2.5">
                                <i class="fa-solid fa-circle-check text-dss mt-0.5 shrink-0"></i>
                                <span><strong>Hồ sơ năng lực đầy đủ:</strong> Sẵn sàng tham gia đấu thầu, cung cấp CO/CQ và hóa đơn VAT hợp lệ.</span>
                            </li>
                        </ul>
                    </div>
                </div>

                <!-- Tầm nhìn – Sứ mệnh – Giá trị cốt lõi -->
                <div id="tam-nhin-su-menh" class="grid grid-cols-1 md:grid-cols-3 gap-3.5">
                    <div class="p-4 rounded-xl border border-gray-200 bg-white">
                        <div class="flex items-center gap-2.5 mb-2">
                            <span class="w-8 h-8 rounded-lg bg-dss-light text-dss flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-eye text-sm"></i>
                            </span>
                            <h4 class="text-sm font-bold text-gray-900 uppercase">Tầm nhìn</h4>
                        </div>
                        <p class="text-xs sm:text-[13px] text-gray-600 leading-relaxed">Trở thành đối tác phân phối và tích hợp hệ thống an ninh AIoT, hạ tầng viễn thông và chuyển đổi số tin cậy hàng đầu tại Đà Nẵng và khu vực miền Trung.</p>
                    </div>
                    <div class="p-4 rounded-xl border border-gray-200 bg-white">
                        <div class="flex items-center gap-2.5 mb-2">
                            <span class="w-8 h-8 rounded-lg bg-dss-light text-dss flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-bullseye text-sm"></i>
                            </span>
                            <h4 class="text-sm font-bold text-gray-900 uppercase">Sứ mệnh</h4>
                        </div>
                        <p class="text-xs sm:text-[13px] text-gray-600 leading-relaxed">Ứng dụng công nghệ thông minh vào thực tiễn để bảo vệ an toàn tài sản, tối ưu chi phí vận hành và nâng cao trải nghiệm sống hiện đại cho mọi gia đình và doanh nghiệp.</p>
                    </div>
                    <div class="p-4 rounded-xl border border-gray-200 bg-white">
                        <div class="flex items-center gap-2.5 mb-2">
                            <span class="w-8 h-8 rounded-lg bg-dss-light text-dss flex items-center justify-center shrink-0">
                                <i class="fa-solid fa-shield-halved text-sm"></i>
                            </span>
                            <h4 class="text-sm font-bold text-gray-900 uppercase">Giá trị cốt lõi</h4>
                        </div>
                        <p class="text-xs sm:text-[13px] text-gray-600 leading-relaxed"><strong>Chính hãng – Tận tâm – Chuyên nghiệp – Đồng hành bền vững</strong> cùng đại lý kỹ thuật và khách hàng từ khâu tư vấn đến hậu mãi dài lâu.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ======================== PHẦN VI: DỰ ÁN ĐÃ TRIỂN KHAI & KHÁCH HÀNG / ĐỐI TÁC ======================== -->
        <section id="du-an" class="py-6 sm:py-8">
            <div class="dss-wrap">
                <div class="ux-section-title">
                    <h2 class="text-base sm:text-lg lg:text-xl">Dự án tiêu biểu & Đối tác</h2>
                </div>

                <!-- 4 Dự án đã triển khai -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 mb-6">
                    <div class="flatsome-card p-4">
                        <div class="text-xs font-bold text-dss mb-1">KCN Hòa Khánh – Đà Nẵng</div>
                        <h3 class="text-sm font-bold text-gray-900 mb-1.5">Hệ thống 64 Camera IP AI WizSense & Đầu ghi NVR5832-EI</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Giám sát dây chuyền sản xuất, nhận diện phương tiện ra vào cổng và lưu trữ tập trung 30 ngày liên tục.</p>
                    </div>
                    <div class="flatsome-card p-4">
                        <div class="text-xs font-bold text-dss mb-1">Khách sạn Ven Biển Mỹ Khê</div>
                        <h3 class="text-sm font-bold text-gray-900 mb-1.5">Hạ tầng Wifi Doanh nghiệp & Khóa thông minh</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Thi công Switch PoE quản lý, phủ sóng Wifi tốc độ cao toàn bộ 14 tầng cùng hệ thống kiểm soát ra vào thẻ từ.</p>
                    </div>
                    <div class="flatsome-card p-4">
                        <div class="text-xs font-bold text-dss mb-1">Hệ thống Trường học Quốc tế</div>
                        <h3 class="text-sm font-bold text-gray-900 mb-1.5">Màn hình tương tác 4K 65" & Camera lớp học</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Trang bị màn hình tương tác Dahua Android 14 tích hợp camera 48MP phục vụ giảng dạy thông minh 4.0.</p>
                    </div>
                    <div class="flatsome-card p-4">
                        <div class="text-xs font-bold text-dss mb-1">Khu Biệt thự Euro Village</div>
                        <h3 class="text-sm font-bold text-gray-900 mb-1.5">Trọn bộ Smart Home, Chuông cửa Wifi & Báo động Hub 2</h3>
                        <p class="text-xs text-gray-600 leading-relaxed">Tích hợp khóa tự động VOC T6, cảm biến rèm cửa ARD1611-W và camera Smart Dual Light có màu ban đêm.</p>
                    </div>
                </div>

                <!-- Khách hàng & Đối tác tiêu biểu -->
                <div class="bg-white rounded-xl border border-gray-200 p-4">
                    <div class="text-xs font-bold uppercase text-gray-500 text-center mb-3">Thương hiệu & Đối tác chiến lược đồng hành cùng DSS Đà Nẵng</div>
                    <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2.5">
                        <div class="py-2.5 px-3 rounded-lg bg-gray-50 border border-gray-100 text-center font-extrabold text-sm text-dss-dark">DAHUA</div>
                        <div class="py-2.5 px-3 rounded-lg bg-gray-50 border border-gray-100 text-center font-extrabold text-sm text-gray-700">DSS VIETNAM</div>
                        <div class="py-2.5 px-3 rounded-lg bg-gray-50 border border-gray-100 text-center font-extrabold text-sm text-gray-700">IMOU</div>
                        <div class="py-2.5 px-3 rounded-lg bg-gray-50 border border-gray-100 text-center font-extrabold text-sm text-gray-700">VOC SMART</div>
                        <div class="py-2.5 px-3 rounded-lg bg-gray-50 border border-gray-100 text-center font-extrabold text-sm text-gray-700">H3C NETWORK</div>
                        <div class="py-2.5 px-3 rounded-lg bg-gray-50 border border-gray-100 text-center font-extrabold text-sm text-gray-700">ZKTECO</div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ======================== PHẦN VII: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC / KIẾN THỨC) ======================== -->
        <section id="tin-tuc" class="py-6 sm:py-8 bg-white border-y border-gray-100">
            <div class="dss-wrap">
                <div class="ux-section-title flex-col sm:flex-row sm:items-end">
                    <h2 class="text-base sm:text-lg lg:text-xl">Tin tức & Kiến thức công nghệ</h2>
                    <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pt-1 sm:pt-0">
                        <button type="button" onclick="filterArticles('all')" data-art="all" class="art-btn px-2.5 py-1 rounded-lg text-[11.5px] font-semibold whitespace-nowrap bg-dss text-white">Tất cả bài viết</button>
                        <button type="button" onclick="filterArticles('cong-nghe')" data-art="cong-nghe" class="art-btn px-2.5 py-1 rounded-lg text-[11.5px] font-semibold whitespace-nowrap bg-gray-100 text-gray-700 hover:text-dss">Tin tức & Công nghệ mới</button>
                        <button type="button" onclick="filterArticles('huong-dan')" data-art="huong-dan" class="art-btn px-2.5 py-1 rounded-lg text-[11.5px] font-semibold whitespace-nowrap bg-gray-100 text-gray-700 hover:text-dss">Hướng dẫn & Kỹ thuật</button>
                    </div>
                </div>

                <div id="articlesGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5 sm:gap-4">
                    <!-- Bài viết được render bằng JavaScript -->
                </div>
            </div>
        </section>

        <!-- ======================== PHẦN VIII: FORM YÊU CẦU BÁO GIÁ, GOOGLE MAP & FANPAGE NGAY TRANG CHỦ ======================== -->
        <section id="lien-he" class="py-6 sm:py-9">
            <div class="dss-wrap">
                <div class="ux-section-title">
                    <h2 class="text-base sm:text-lg lg:text-xl">Liên hệ, Báo giá nhanh & Kết nối DSS Đà Nẵng</h2>
                </div>

                <!-- Hàng trên: Form yêu cầu báo giá + Fanpage Facebook chính thức -->
                <div id="bao-gia-nhanh" class="grid grid-cols-1 lg:grid-cols-12 gap-5 mb-5">
                    <!-- Form gửi yêu cầu báo giá / Tư vấn nhanh -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-gray-200 p-4 sm:p-6 shadow-sm">
                        <h3 class="text-base font-bold text-dss-dark uppercase mb-1">Gửi yêu cầu báo giá & Tư vấn nhanh</h3>
                        <p class="text-xs sm:text-sm text-gray-500 mb-4">Để lại thông tin, đội ngũ kỹ sư DSS Đà Nẵng sẽ liên hệ khảo sát và gửi bảng báo giá tốt nhất trong vòng 15 phút.</p>

                        <form id="quoteForm" class="space-y-3">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                                    <input type="text" id="qName" required placeholder="Nhập họ tên của bạn"
                                           class="w-full h-10 px-3 text-sm border border-gray-200 rounded-lg focus:outline-none focus:border-dss">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input type="tel" id="qPhone" required placeholder="VD: 0948 988 112"
                                           class="w-full h-10 px-3 text-sm border border-gray-200 rounded-lg focus:outline-none focus:border-dss">
                                </div>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Danh mục quan tâm</label>
                                    <select id="qService" class="w-full h-10 px-3 text-sm border border-gray-200 rounded-lg bg-white focus:outline-none focus:border-dss">
                                        <option value="Thiết bị An ninh & Giám sát">Thiết bị An ninh & Giám sát</option>
                                        <option value="Thiết bị Mạng & Hạ tầng Viễn thông">Thiết bị Mạng & Hạ tầng Viễn thông</option>
                                        <option value="Thiết bị Thông minh (Smart Home & Văn phòng)">Thiết bị Thông minh (Smart Home & Văn phòng)</option>
                                        <option value="Phần mềm, Hệ thống & Giải pháp Số">Phần mềm, Hệ thống & Giải pháp Số</option>
                                        <option value="Lắp đặt, Thi công & Bảo trì tại Đà Nẵng">Lắp đặt, Thi công & Bảo trì tại Đà Nẵng</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qAddress" class="block text-xs font-semibold text-gray-700 mb-1">Khu vực lắp đặt / Giao hàng</label>
                                    <input type="text" id="qAddress" placeholder="VD: Thanh Khê, Hải Châu, Đà Nẵng..."
                                           class="w-full h-10 px-3 text-sm border border-gray-200 rounded-lg focus:outline-none focus:border-dss">
                                </div>
                            </div>
                            <div>
                                <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Nội dung yêu cầu / Mã sản phẩm cần báo giá</label>
                                <textarea id="qNote" rows="3" placeholder="Ví dụ: Cần lắp 4 camera IP Dahua ngoài trời + 1 đầu ghi..."
                                          class="w-full p-3 text-sm border border-gray-200 rounded-lg focus:outline-none focus:border-dss"></textarea>
                            </div>
                            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                                <button type="submit"
                                        class="px-6 py-2.5 rounded-lg bg-dss hover:bg-dss-dark text-white font-bold text-sm transition shadow-sm">
                                    <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá ngay
                                </button>
                                <span class="text-xs text-gray-500">Hoặc gọi trực tiếp: <a href="tel:0948988112" class="font-bold text-dss-dark">0948.988.112</a></span>
                            </div>
                        </form>
                    </div>

                    <!-- Fanpage Facebook nhúng trực tiếp ra ngoài trang chủ -->
                    <div class="lg:col-span-5 bg-white rounded-xl border border-gray-200 p-4 sm:p-5 shadow-sm flex flex-col">
                        <div class="flex items-center justify-between mb-3">
                            <h3 class="text-sm sm:text-base font-bold text-dss-dark uppercase flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-lg"></i>
                                Fanpage chính thức
                            </h3>
                            <a href="https://www.facebook.com/dssvietnamofficical" target="_blank" rel="noopener noreferrer"
                               class="text-xs font-semibold text-[#1877F2] hover:underline">
                                Mở Facebook &rarr;
                            </a>
                        </div>

                        <!-- Facebook Page Plugin iframe -->
                        <div class="w-full overflow-hidden rounded-lg border border-gray-100 bg-gray-50 flex-1 min-h-[290px]">
                            <iframe
                                title="Fanpage DSS Việt Nam Official"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fdssvietnamofficical&tabs=timeline&width=500&height=310&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                width="100%" height="310" style="border:none;overflow:hidden;width:100%;"
                                scrolling="no" frameborder="0" allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>

                        <!-- Thẻ dự phòng liên kết nhanh Fanpage -->
                        <div class="mt-3 p-3 rounded-lg bg-dss-light/70 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <img src="https://lh3.googleusercontent.com/d/1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S=w200"
                                     alt="DSS Fanpage"
                                     onerror="gdriveFallback(this, '1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S', 'DSS')"
                                     class="w-9 h-9 rounded-full bg-white p-1 object-contain border border-dss/20 shrink-0">
                                <div class="min-w-0">
                                    <div class="text-xs font-bold text-gray-900 truncate">DSS Việt Nam / DSS Đà Nẵng</div>
                                    <div class="text-[11px] text-gray-600 truncate">facebook.com/dssvietnamofficical</div>
                                </div>
                            </div>
                            <a href="https://www.facebook.com/dssvietnamofficical" target="_blank" rel="noopener noreferrer"
                               class="shrink-0 px-3 py-1.5 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition">
                                Theo dõi
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Hàng dưới: Bản đồ Google Map hiển thị trực tiếp ngoài trang chủ + Thông tin văn phòng Đà Nẵng -->
                <div class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm">
                    <div class="grid grid-cols-1 lg:grid-cols-12">
                        <div class="lg:col-span-4 p-4 sm:p-6 bg-dss-darker text-white flex flex-col justify-between space-y-4">
                            <div>
                                <h3 class="text-sm sm:text-base font-bold uppercase mb-3">Văn phòng giao dịch Đà Nẵng</h3>
                                <ul class="space-y-3 text-xs sm:text-sm text-green-50">
                                    <li class="flex items-start gap-2.5">
                                        <i class="fa-solid fa-building mt-1 text-green-300 shrink-0"></i>
                                        <span><strong>CÔNG TY TNHH CÔNG NGHỆ DSS ĐÀ NẴNG</strong></span>
                                    </li>
                                    <li class="flex items-start gap-2.5">
                                        <i class="fa-solid fa-location-dot mt-1 text-green-300 shrink-0"></i>
                                        <span>10 Tân Trào, Phường Thanh Khê, TP Đà Nẵng</span>
                                    </li>
                                    <li class="flex items-start gap-2.5">
                                        <i class="fa-solid fa-phone mt-1 text-green-300 shrink-0"></i>
                                        <span>Hotline / Zalo: <a href="tel:0948988112" class="font-bold text-white hover:underline">0948.988.112</a></span>
                                    </li>
                                    <li class="flex items-start gap-2.5">
                                        <i class="fa-solid fa-globe mt-1 text-green-300 shrink-0"></i>
                                        <span>Website: <strong>dssdanang.com</strong></span>
                                    </li>
                                    <li class="flex items-start gap-2.5">
                                        <i class="fa-solid fa-clock mt-1 text-green-300 shrink-0"></i>
                                        <span>Giờ làm việc: Thứ 2 – Thứ 7 (08:00 – 17:30)</span>
                                    </li>
                                </ul>
                            </div>
                            <a href="https://maps.google.com/?q=10+T%C3%A2n+Tr%C3%A0o,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer"
                               class="inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg bg-white text-dss-darker hover:bg-green-50 font-bold text-xs sm:text-sm transition">
                                <i class="fa-solid fa-diamond-turn-right"></i>
                                Chỉ đường trên Google Maps
                            </a>
                        </div>
                        <div class="lg:col-span-8 min-h-[280px] sm:min-h-[340px] bg-gray-100">
                            <iframe
                                title="Bản đồ Công ty TNHH Công nghệ DSS Đà Nẵng - 10 Tân Trào, Phường Thanh Khê, TP Đà Nẵng"
                                src="https://maps.google.com/maps?q=10+T%C3%A2n+Tr%C3%A0o,+Thanh+Kh%C3%AA,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                width="100%" height="100%" style="border:0; min-height: 300px;" allowfullscreen="" loading="lazy"
                                referrerpolicy="no-referrer-when-downgrade">
                            </iframe>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ======================== FOOTER CHUẨN FLATSOME ======================== -->
    <footer class="bg-[#0F1F17] text-gray-300 pt-8 pb-6 w-full max-w-full overflow-x-hidden">
        <div class="dss-wrap">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-6 border-b border-white/10">
                <div class="space-y-2.5">
                    <div class="inline-flex items-center gap-2 bg-white px-2.5 py-1.5 rounded-lg">
                        <img src="https://lh3.googleusercontent.com/d/1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S=w400"
                             alt="Logo DSS Đà Nẵng"
                             onerror="gdriveFallback(this, '1l6ElznZ9QAhIXlLUNh5QHb2oisKhEq9S', 'DSS')"
                             class="h-7 w-auto object-contain">
                        <span class="text-xs font-extrabold text-dss-dark">DSS ĐÀ NẴNG</span>
                    </div>
                    <p class="text-xs leading-relaxed text-gray-400">
                        CÔNG TY TNHH CÔNG NGHỆ DSS ĐÀ NẴNG – Phân phối chính hãng Camera Dahua, Thiết bị mạng, Nhà thông minh và Giải pháp chuyển đổi số tại Đà Nẵng & miền Trung.
                    </p>
                    <div class="text-xs text-gray-300 space-y-1">
                        <div><i class="fa-solid fa-location-dot text-dss-mid mr-1.5"></i>10 Tân Trào, Phường Thanh Khê, TP Đà Nẵng</div>
                        <div><i class="fa-solid fa-phone text-dss-mid mr-1.5"></i>Hotline: <a href="tel:0948988112" class="text-white font-semibold">0948.988.112</a></div>
                        <div><i class="fa-solid fa-globe text-dss-mid mr-1.5"></i>dssdanang.com</div>
                    </div>
                </div>

                <div>
                    <h4 class="text-xs font-bold uppercase text-white mb-3 tracking-wider">Danh mục sản phẩm</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('an-ninh')" class="hover:text-green-400 transition">1. Thiết bị An ninh & Giám sát</a></li>
                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('mang')" class="hover:text-green-400 transition">2. Thiết bị Mạng & Hạ tầng Viễn thông</a></li>
                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('thong-minh')" class="hover:text-green-400 transition">3. Thiết bị Thông minh (Smart Home)</a></li>
                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('phan-mem')" class="hover:text-green-400 transition">4. Phần mềm, Hệ thống & Giải pháp Số</a></li>
                        <li><a href="#san-pham" onclick="selectCategoryAndScroll('linh-kien')" class="hover:text-green-400 transition">5. Linh kiện, Phụ kiện & Thiết bị hỗ trợ</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-xs font-bold uppercase text-white mb-3 tracking-wider">Giải pháp & Dịch vụ</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#giai-phap" class="hover:text-green-400 transition">Giải pháp Chuyển đổi số Doanh nghiệp</a></li>
                        <li><a href="#giai-phap" class="hover:text-green-400 transition">Giải pháp Smart Home & Tòa nhà thông minh</a></li>
                        <li><a href="#dich-vu" class="hover:text-green-400 transition">Tư vấn, thiết kế & thi công hệ thống</a></li>
                        <li><a href="#dich-vu" class="hover:text-green-400 transition">Lắp đặt, cấu hình & tích hợp thiết bị</a></li>
                        <li><a href="#dich-vu" class="hover:text-green-400 transition">Bảo trì, sửa chữa kỹ thuật tại miền Trung</a></li>
                    </ul>
                </div>

                <div>
                    <h4 class="text-xs font-bold uppercase text-white mb-3 tracking-wider">Hỗ trợ khách hàng</h4>
                    <ul class="space-y-1.5 text-xs">
                        <li><a href="#gioi-thieu" class="hover:text-green-400 transition">Giới thiệu & Hồ sơ năng lực</a></li>
                        <li><a href="#du-an" class="hover:text-green-400 transition">Dự án đã triển khai</a></li>
                        <li><a href="#tin-tuc" class="hover:text-green-400 transition">Tin tức & Hướng dẫn kỹ thuật</a></li>
                        <li><a href="#bao-gia-nhanh" class="hover:text-green-400 transition">Đăng ký báo giá dự án / đại lý</a></li>
                        <li><a href="https://www.facebook.com/dssvietnamofficical" target="_blank" rel="noopener noreferrer" class="hover:text-green-400 transition">Fanpage DSS Việt Nam Official</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-4 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-gray-400">
                <div>&copy; 2026 CÔNG TY TNHH CÔNG NGHỆ DSS ĐÀ NẴNG (dssdanang.com). Bảo lưu mọi quyền.</div>
                <div>MST: 0401874904 • 10 Tân Trào, P. Thanh Khê, TP Đà Nẵng</div>
            </div>
        </div>
    </footer>

    <!-- ======================== CỤM NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MÁY TÍNH & ĐIỆN THOẠI) ======================== -->
    <div class="fixed bottom-4 right-2.5 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5 sm:gap-3">
        <!-- Nút Zalo nổi bật -->
        <a href="https://zalo.me/0948988112" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0948.988.112"
           class="pulse-zalo group flex items-center gap-2 bg-gradient-to-r from-[#0068FF] to-[#0091FF] hover:from-[#0055D4] hover:to-[#007BE0] text-white border-2 border-white rounded-full shadow-xl h-11 sm:h-12 px-3 sm:px-4 transition-transform hover:scale-105">
            <span class="font-black text-[11px] sm:text-xs tracking-tight bg-white text-[#0068FF] rounded-full w-7 h-7 flex items-center justify-center shrink-0 shadow-sm">Zalo</span>
            <span class="text-[12px] sm:text-[13px] font-extrabold whitespace-nowrap pr-0.5">Chat Zalo</span>
        </a>

        <!-- Nút Facebook nổi bật -->
        <a href="https://www.facebook.com/dssvietnamofficical" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook DSS"
           class="group flex items-center gap-2 bg-gradient-to-r from-[#1877F2] to-[#0E5AD6] hover:from-[#125EC4] hover:to-[#0A47AD] text-white border-2 border-white rounded-full shadow-xl h-11 sm:h-12 px-3 sm:px-4 transition-transform hover:scale-105">
            <span class="bg-white text-[#1877F2] rounded-full w-7 h-7 flex items-center justify-center shrink-0 shadow-sm">
                <i class="fa-brands fa-facebook-f text-sm"></i>
            </span>
            <span class="text-[12px] sm:text-[13px] font-extrabold whitespace-nowrap pr-0.5">Facebook</span>
        </a>

        <!-- Nút Hotline nổi bật nhất -->
        <a href="tel:0948988112" aria-label="Gọi Hotline 0948.988.112"
           class="pulse-hotline group flex items-center gap-2 bg-gradient-to-r from-[#DC2626] to-[#EF4444] hover:from-[#B91C1C] hover:to-[#DC2626] text-white border-2 border-white rounded-full shadow-2xl h-12 sm:h-[52px] px-3.5 sm:px-4 transition-transform hover:scale-105">
            <span class="bg-white text-[#DC2626] rounded-full w-7 h-7 sm:w-8 sm:h-8 flex items-center justify-center shrink-0 shadow-sm">
                <i class="fa-solid fa-phone-volume text-sm icon-ring-shake"></i>
            </span>
            <span class="flex flex-col leading-none pr-0.5">
                <span class="text-[9.5px] sm:text-[10px] font-bold uppercase tracking-wider text-red-100">Gọi ngay</span>
                <span class="text-[13px] sm:text-[14px] font-black whitespace-nowrap tracking-tight">0948.988.112</span>
            </span>
        </a>
    </div>

    <!-- ======================== NGĂN KÉO GIỎ HÀNG (CART DRAWER) ======================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 h-full w-[92%] max-w-[380px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
        <div class="flex items-center justify-between px-4 py-3.5 border-b border-gray-100 bg-dss text-white">
            <div class="font-bold text-sm uppercase flex items-center gap-2">
                <i class="fa-solid fa-cart-shopping"></i>
                Giỏ hàng của bạn (<span id="cartDrawerCount">0</span>)
            </div>
            <button type="button" id="closeCartBtn" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg bg-white/15 hover:bg-white/25 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
        </div>

        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-3.5 space-y-3">
            <!-- Các sản phẩm trong giỏ hàng -->
        </div>

        <div class="p-4 border-t border-gray-100 bg-gray-50 space-y-3">
            <div class="flex items-center justify-between text-sm">
                <span class="font-semibold text-gray-600">Tạm tính:</span>
                <span id="cartTotalPrice" class="text-base font-extrabold text-red-600">0₫</span>
            </div>
            <button type="button" onclick="checkoutFromCart()"
                    class="w-full py-2.5 rounded-lg bg-dss hover:bg-dss-dark text-white font-bold text-sm transition">
                Gửi đơn đặt hàng / Báo giá
            </button>
        </div>
    </aside>

    <!-- ======================== MODAL XEM CHI TIẾT SẢN PHẨM & BÀI VIẾT ======================== -->
    <div id="detailModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeDetailModal()" aria-label="Đóng"
                    class="sticky top-3 float-right mr-3 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center z-10">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailModalBody" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ======================== HỘP THÔNG BÁO TOAST (THAY THẾ ALERT) ======================== -->
    <div id="toastBox" class="fixed top-16 right-3 sm:right-5 z-[60] max-w-xs sm:max-w-sm transform translate-x-[130%] transition-transform duration-300">
        <div class="bg-dss-darker text-white px-4 py-3 rounded-xl shadow-xl flex items-start gap-2.5 border border-green-400/30">
            <i class="fa-solid fa-circle-check text-green-300 mt-0.5 shrink-0"></i>
            <div id="toastMessage" class="text-xs sm:text-[13px] leading-snug font-medium"></div>
        </div>
    </div>

    <!-- ======================== JAVASCRIPT DỮ LIỆU & TƯƠNG TÁC WEBSITE ======================== -->
    <script>
        /* =========================================================================
           1. HÀM TẢI ẢNH GOOGLE DRIVE ỔN ĐỊNH KÈM DỰ PHÒNG ĐA TẦNG
           ========================================================================= */
        function gdriveImg(id) {
            return `https://lh3.googleusercontent.com/d/${id}=w900`;
        }

        function gdriveFallback(img, id, label) {
            if (id && !img.dataset.triedThumb) {
                img.dataset.triedThumb = '1';
                img.src = `https://drive.google.com/thumbnail?id=${id}&sz=w900`;
            } else if (!img.dataset.triedFallback) {
                img.dataset.triedFallback = '1';
                const safeText = encodeURIComponent((label || 'DSS Da Nang').slice(0, 26));
                img.src = `https://placehold.co/600x450/e8f7ee/006b34?text=${safeText}`;
            }
        }

        function formatVND(amount) {
            if (!amount || amount <= 0) return 'Liên hệ báo giá';
            return amount.toLocaleString('vi-VN') + '₫';
        }

        /* =========================================================================
           2. DỮ LIỆU ĐẦY ĐỦ 5 NHÓM SẢN PHẨM CHÍNH HÃNG TỪ DSS ĐÀ NẴNG
           ========================================================================= */
        const products = [
            // --- 1. THIẾT BỊ AN NINH & GIÁM SÁT ---
            {
                id: 'sp-01',
                category: 'an-ninh',
                subCategory: 'Camera giám sát',
                type: 'Camera IP / Camera Wifi',
                name: 'Camera IP Dahua DH-IPC-HFW2249T-ZAS-IL 2MP, zoom motor, Smart Dual Light',
                price: 2350000,
                oldPrice: 2850000,
                discount: 18,
                driveId: '1JT8rWRsMcw-ErkVfOoAqqh0-0mq52HaN',
                specs: 'Độ phân giải 2MP WizSense, ống kính zoom motor 2.7mm–13.5mm, công nghệ ánh sáng kép thông minh Smart Dual Light, tích hợp Mic, chuẩn IP67 chống nước.'
            },
            {
                id: 'sp-02',
                category: 'an-ninh',
                subCategory: 'Camera giám sát',
                type: 'Camera analog / HDCVI / HD-TVI',
                name: 'Camera Dahua HAC-HFW1200THP-S4 2.0 Megapixel thế hệ S4 tích hợp OSD',
                price: 590000,
                oldPrice: 750000,
                discount: 21,
                driveId: '1BXU1F0OTLSQfk6zjCy_p_EUv7Od3vCxX',
                specs: 'Cảm biến 2.0MP Full HD 1080P thế hệ S4, hỗ trợ CVI/TVI/AHD/CVBS qua menu OSD, hồng ngoại thông minh tầm xa 80m, vỏ kim loại đạt chuẩn IP67.'
            },
            {
                id: 'sp-03',
                category: 'an-ninh',
                subCategory: 'Camera giám sát',
                type: 'Camera AI / Nhận diện khuôn mặt / Chuyển động',
                name: 'Camera IP Dahua DH-IPC-HDW5241TMP-AS 2.0MP Tích hợp Mic',
                price: 2190000,
                oldPrice: 2690000,
                discount: 19,
                driveId: '1CwlIn64ALr3zLaqBzNp3_Fh2aFeqD3WV',
                specs: 'Dòng WizMind AI nhận diện khuôn mặt, đếm người, bảo vệ chu vi thông minh, Starlight siêu nhạy sáng, tích hợp micro thu âm rõ nét.'
            },
            {
                id: 'sp-04',
                category: 'an-ninh',
                subCategory: 'Camera giám sát',
                type: 'Camera ngoài trời / Camera PTZ xoay 360°',
                name: 'Camera IP 4G DAHUA DH-IPC-HFW2441DG-4G-SP-B-MAX 4MP Tích hợp Pin NLMT',
                price: 4650000,
                oldPrice: 5500000,
                discount: 15,
                driveId: '1uUVDobXkAcfkNvyEkWh2V9R7-DPzLiSn',
                specs: 'Camera 4MP kết nối SIM 4G độc lập, tích hợp tấm pin năng lượng mặt trời công suất cao, đàm thoại 2 chiều, lý tưởng cho công trình, nông trại, khu vực không có điện lưới.'
            },
            {
                id: 'sp-05',
                category: 'an-ninh',
                subCategory: 'Đầu ghi hình & Lưu trữ',
                type: 'Đầu ghi hình NVR / DVR',
                name: 'Đầu ghi Dahua DHI-NVR5832-EI 32 kênh WizSense, 8 khay ổ cứng',
                price: 14900000,
                oldPrice: 17800000,
                discount: 16,
                driveId: '1nQZSLe_5IUSdJ03BQSDqpDMnxAZhUByf',
                specs: 'Đầu ghi IP 32 kênh WizSense AI, hỗ trợ 8 khay ổ cứng SATA dung lượng lớn, băng thông đầu vào 384Mbps, giải mã 4K, phù hợp dự án doanh nghiệp & nhà xưởng.'
            },
            {
                id: 'sp-06',
                category: 'an-ninh',
                subCategory: 'Đầu ghi hình & Lưu trữ',
                type: 'Ổ cứng chuyên dụng cho camera',
                name: 'Ổ cứng SSD Dahua C800A 256GB SATA III 6Gb/s',
                price: 650000,
                oldPrice: 790000,
                discount: 18,
                driveId: '1m_dkvUj9hYorhkuhwl9aMq5iZByOpOV-',
                specs: 'Chuẩn 2.5 inch SATA III 6Gb/s, tốc độ đọc ghi cao, chip nhớ 3D NAND bền bỉ hoạt động ổn định 24/7, bảo hành chính hãng 36 tháng.'
            },
            {
                id: 'sp-07',
                category: 'an-ninh',
                subCategory: 'Đầu ghi hình & Lưu trữ',
                type: 'Thẻ nhớ & Thiết bị lưu trữ mạng (NAS)',
                name: 'Thẻ nhớ Micro SD 512Gb DAHUA DHI-TF-C100/512GB',
                price: 1150000,
                oldPrice: 1390000,
                discount: 17,
                driveId: '1n97cGjSPkNZRoHu7oWeiAKYbN5asbdMz',
                specs: 'Dung lượng 512GB chuẩn Class 10 / U3 / V30, chuyên dụng ghi hình liên tục độ phân giải 4K cho camera Wifi, camera hành trình và thiết bị lưu trữ.'
            },
            {
                id: 'sp-08',
                category: 'an-ninh',
                subCategory: 'Kiểm soát ra vào & Chấm công',
                type: 'Máy chấm công vân tay / Khuôn mặt / Thẻ từ',
                name: 'Khóa Tự Động VOC T6 Push Pull',
                price: 8900000,
                oldPrice: 11500000,
                discount: 23,
                driveId: '1XTdtr9ckeimaLCi9042c_obLivZmcCkM',
                specs: 'Khóa cửa tự động Push-Pull cao cấp mở khóa bằng vân tay siêu nhạy, mã số ảo chống nhìn trộm, thẻ từ, chìa cơ, thân hợp kim nguyên khối chống cạy phá.'
            },
            {
                id: 'sp-09',
                category: 'an-ninh',
                subCategory: 'Kiểm soát ra vào & Chấm công',
                type: 'Khóa cửa thông minh / Khóa điện từ / Chuông cửa màn hình',
                name: 'Khoá cửa điện tử Dahua ASL2101S-L, ASL2101S-R',
                price: 3450000,
                oldPrice: 4100000,
                discount: 16,
                driveId: '1Abt4-wVx8uuAnrskKlwt1oUangZBdS4j',
                specs: 'Hỗ trợ mở khóa bằng thẻ Mifare, mật khẩu, Bluetooth App và chìa cơ; thiết kế chuyên dụng cho cửa nhôm kính, cửa gỗ văn phòng và căn hộ.'
            },
            {
                id: 'sp-10',
                category: 'an-ninh',
                subCategory: 'Kiểm soát ra vào & Chấm công',
                type: 'Hệ thống kiểm soát cổng / Bãi giữ xe thông minh',
                name: 'Bộ Kiểm Soát Ra Vào Độc Lập DaHua ASI1201E/ASI1201E-D',
                price: 1290000,
                oldPrice: 1550000,
                discount: 17,
                driveId: '1ccOAejcDDwf3bERiZjlukp3fsMONZN95',
                specs: 'Hỗ trợ 30.000 thẻ và 150.000 bản ghi sự kiện, bàn phím cảm ứng có đèn nền, chuẩn chống nước IP65 lắp đặt trong nhà & ngoài trời cho cổng và bãi giữ xe.'
            },

            // --- 2. THIẾT BỊ MẠNG & HẠ TẦNG VIỄN THÔNG ---
            {
                id: 'sp-11',
                category: 'mang',
                subCategory: 'Định tuyến & Chuyển mạch',
                type: 'Router / Firewall / Cân bằng tải',
                name: 'Router MR403',
                price: 1190000,
                oldPrice: 1450000,
                discount: 18,
                driveId: '1UnUbENZtNsbYR9kQk4fMKKhok1VGjNQL',
                specs: 'Router Wifi 4G LTE tốc độ 300Mbps tích hợp khe cắm Nano SIM, 1 cổng WAN + 3 cổng LAN 10/100Mbps, phát sóng ổn định cho văn phòng, cửa hàng và camera.'
            },
            {
                id: 'sp-12',
                category: 'mang',
                subCategory: 'Định tuyến & Chuyển mạch',
                type: 'Switch mạng (Switch PoE, Switch quản lý, Switch phổ thông)',
                name: 'Switch Gigabit Ethernet 5 cổng',
                price: 390000,
                oldPrice: 490000,
                discount: 20,
                driveId: '1sS2vWLBnT2QVA0HXzBk8LAXGU3FP50E3',
                specs: '5 cổng RJ45 Gigabit 10/100/1000Mbps tự động điều chỉnh tốc độ, cắm là chạy (Plug & Play), vỏ tản nhiệt bền bỉ hoạt động ổn định 24/7.'
            },
            {
                id: 'sp-13',
                category: 'mang',
                subCategory: 'Wifi & Kết nối không dây',
                type: 'Bộ phát Wifi doanh nghiệp (Access Point) & Switch PoE',
                name: 'Switch PoE DAHUA DH-PFS3005-4ET-60 (4 PoE, 1 uplink, 60W)',
                price: 780000,
                oldPrice: 950000,
                discount: 18,
                driveId: '151mR0ac_JeDI7Pard1WyfqEdl8Zhfsm3',
                specs: '4 cổng PoE chuẩn IEEE802.3af/at tổng công suất 60W + 1 cổng Uplink, hỗ trợ chế độ truyền xa 250m cho Camera IP và Access Point doanh nghiệp.'
            },
            {
                id: 'sp-14',
                category: 'mang',
                subCategory: 'Wifi & Kết nối không dây',
                type: 'Thiết bị thu phát Wifi ngoài trời / Điểm-tới-điểm (PtP / PtMP)',
                name: 'Wireless Bridge WBC5-90AC-01P',
                price: 1650000,
                oldPrice: 1990000,
                discount: 17,
                driveId: '16qrqhx0Mu1_FjPRoXMzyo0P6PtPBqeWA',
                specs: 'Bộ thu phát Wifi ngoài trời chuẩn 5.8GHz 802.11ac tốc độ 867Mbps, khoảng cách truyền dẫn Điểm-tới-Điểm (PtP/PtMP) lên đến 1km, chuyên dụng cho camera & thang máy.'
            },
            {
                id: 'sp-15',
                category: 'mang',
                subCategory: 'Vật tư & Hạ tầng cáp',
                type: 'Cáp mạng (Cat5e, Cat6, Cat6A), cáp quang',
                name: 'Dây cáp mạng UTP CAT5e DAHUA DH-PFM920I-5EUN',
                price: 1850000,
                oldPrice: 2200000,
                discount: 16,
                driveId: '1ZCF3IxRaTw2dG-In_C1UGywZT8ROQpb9',
                specs: 'Thùng 305 mét cáp mạng UTP Cat5e lõi đồng nguyên chất 99.97% tiết diện 0.45mm, truyền tín hiệu PoE ổn định, vỏ nhựa PVC chống cháy chuẩn dự án.'
            },
            {
                id: 'sp-16',
                category: 'mang',
                subCategory: 'Vật tư & Hạ tầng cáp',
                type: 'Tủ rack, đầu nối, patch panel, thiết bị đo kiểm',
                name: 'Tủ đựng đầu ghi hình camera',
                price: 520000,
                oldPrice: 650000,
                discount: 20,
                driveId: '1nwGu7aWHmowjJtfypXwTiUbUfhAwYss0',
                specs: 'Tủ thép sơn tĩnh điện chống gỉ, có khóa bảo vệ an toàn chống tháo trộm đầu ghi & ổ cứng, thiết kế khe thoáng tản nhiệt tiện lợi treo tường.'
            },

            // --- 3. THIẾT BỊ THÔNG MINH (SMART HOME & VĂN PHÒNG) ---
            {
                id: 'sp-17',
                category: 'thong-minh',
                subCategory: 'Nhà thông minh',
                type: 'Công tắc cảm ứng / Điều khiển thông minh',
                name: 'Nút nhấn chuông cửa Wifi DAHUA DHI-VTO2211G-WP-S2',
                price: 2150000,
                oldPrice: 2590000,
                discount: 17,
                driveId: '1VfQUQp5_2ZOgU2XBgvH-nYuZ1CQ2Q6SW',
                specs: 'Chuông cửa hình IP Wifi độ phân giải 2MP góc rộng, mở khóa cửa từ xa qua ứng dụng DMSS hoặc thẻ từ IC, chuẩn chống nước IP65.'
            },
            {
                id: 'sp-18',
                category: 'thong-minh',
                subCategory: 'Nhà thông minh',
                type: 'Cảm biến chuyển động, cửa, khói, nhiệt độ',
                name: 'Cảm biến chuyển động rèm cửa không dây DAHUA ARD1611-W',
                price: 740000,
                oldPrice: 890000,
                discount: 17,
                driveId: '170uuDusC9ZkG4KuxDwRXPYq5_rj5sp5N',
                specs: 'Cảm biến hồng ngoại dạng rèm bảo vệ hành lang/cửa sổ, phát hiện chuyển động chính xác, miễn nhiễm thú cưng, kết nối không dây tầm xa ổn định.'
            },
            {
                id: 'sp-19',
                category: 'thong-minh',
                subCategory: 'Nhà thông minh',
                type: 'Bộ điều khiển trung tâm (Hub) & Hệ sinh thái nhà thông minh',
                name: 'Dahua Wireless Alarm Hub 2',
                price: 2490000,
                oldPrice: 2950000,
                discount: 16,
                driveId: '1MKun9xf9fOBu7CR5MwdM5QbmH7WAO3xn',
                specs: 'Trung tâm báo động không dây quản lý lên đến 150 thiết bị cảm biến, hỗ trợ kết nối LAN/Wifi/4G dự phòng, tích hợp pin lưu điện và cảnh báo tức thì về điện thoại.'
            },
            {
                id: 'sp-20',
                category: 'thong-minh',
                subCategory: 'Văn phòng thông minh',
                type: 'Màn hình tương tác / Màn hình trình chiếu',
                name: 'Màn hình tương tác Dahua DHI-LCH65-MC410-B-S2 65 inch 4K, Android 14, camera 48MP',
                price: 36900000,
                oldPrice: 43500000,
                discount: 15,
                driveId: '1Yz3TLNxc7m4nMUnsM1fMdTLxk2BYLUzu',
                specs: 'Màn hình cảm ứng 65 inch 4K UHD siêu nét, hệ điều hành Android 14, tích hợp sẵn camera họp 48MP AI Auto Framing & 8 micro đa hướng, chia sẻ màn hình không dây.'
            },
            {
                id: 'sp-21',
                category: 'thong-minh',
                subCategory: 'Văn phòng thông minh',
                type: 'Camera hội nghị trực tuyến / Thiết bị âm thanh phòng họp',
                name: 'Webcam họp hội nghị HD1080P DAHUA DH-VCS-C5B0',
                price: 690000,
                oldPrice: 850000,
                discount: 19,
                driveId: '1fxRfWfeZ2-zltuaixCoQ65YjyZgNwleu',
                specs: 'Webcam Full HD 1080P góc rộng không méo hình, tích hợp micro lọc ồn thông minh, kết nối USB Plug & Play tương thích Zoom, Google Meet, Microsoft Teams.'
            },

            // --- 4. PHẦN MỀM, HỆ THỐNG & GIẢI PHÁP SỐ ---
            {
                id: 'sp-22',
                category: 'phan-mem',
                subCategory: 'Phần mềm quản lý & Vận hành',
                type: 'Phần mềm quản lý bán hàng / Kho / Doanh nghiệp',
                name: 'Phần Mềm Quản Lý Bán Hàng Toàn Diện',
                price: 2900000,
                oldPrice: 3600000,
                discount: 19,
                driveId: '1HsA8_gQlsH-cTD-nDf_491Ifz_Gtcjrj',
                specs: 'Quản lý bán hàng POS, tồn kho theo mã vạch, công nợ, báo cáo doanh thu lợi nhuận theo thời gian thực trên cả máy tính và điện thoại.'
            },
            {
                id: 'sp-23',
                category: 'phan-mem',
                subCategory: 'Phần mềm quản lý & Vận hành',
                type: 'Phần mềm chấm công / Nhân sự / Quản lý khách hàng',
                name: 'Phần mềm Chấm công, Nhân sự & Quản lý Khách hàng (HRM/CRM)',
                price: 3500000,
                oldPrice: 4200000,
                discount: 17,
                driveId: '1fhFBBaPvLFACo750WZ2viODm2uP32425',
                specs: 'Tự động đồng bộ dữ liệu từ máy chấm công khuôn mặt/vân tay, tính bảng lương tự động và quản lý lịch sử chăm sóc khách hàng tập trung.'
            },
            {
                id: 'sp-24',
                category: 'phan-mem',
                subCategory: 'Thiết kế & Phát triển nền tảng số',
                type: 'Thiết kế website doanh nghiệp / Bán hàng / Chuyên trang',
                name: 'Dịch vụ Thiết kế Website Doanh nghiệp / Bán hàng chuẩn Flatsome SEO',
                price: 4900000,
                oldPrice: 6000000,
                discount: 18,
                driveId: '1A5Kf4gl6A5KKqAKOTTWLiUJgLPQ8S_ps',
                specs: 'Thiết kế giao diện chuẩn UX/UI trên Flatsome UX Builder dễ dàng tự quản trị, tối ưu tốc độ tải trang, tương thích 100% di động và chuẩn SEO Google.'
            },
            {
                id: 'sp-25',
                category: 'phan-mem',
                subCategory: 'Thiết kế & Phát triển nền tảng số',
                type: 'Hệ thống quản lý theo yêu cầu & Tích hợp API',
                name: 'Xây dựng Hệ thống Quản lý theo yêu cầu & Tích hợp API Doanh nghiệp',
                price: 0,
                oldPrice: 0,
                discount: 15,
                driveId: '1QmGrNntsJTnU6HoLBYi4-gFfrApVYh8q',
                specs: 'Phát triển phần mềm web/app quản trị đặc thù theo quy trình doanh nghiệp, tích hợp API hóa đơn điện tử, thanh toán, vận chuyển và thiết bị IoT.'
            },

            // --- 5. LINH KIỆN, PHỤ KIỆN & THIẾT BỊ HỖ TRỢ ---
            {
                id: 'sp-26',
                category: 'linh-kien',
                subCategory: 'Phụ kiện lắp đặt',
                type: 'Nguồn camera, bộ chuyển đổi tín hiệu, dây kết nối',
                name: 'Bộ Nguồn Camera 12V-2A, Balun chuyển đổi tín hiệu & Dây kết nối',
                price: 145000,
                oldPrice: 180000,
                discount: 19,
                driveId: '1ZCF3IxRaTw2dG-In_C1UGywZT8ROQpb9',
                specs: 'Adapter nguồn 12V-2A chính hãng ổn định dòng, bộ chuyển đổi tín hiệu chống nhiễu Balun HD, giắc BNC & DC đồng nguyên chất độ bền cao.'
            },
            {
                id: 'sp-27',
                category: 'linh-kien',
                subCategory: 'Phụ kiện lắp đặt',
                type: 'Chân đế, hộp kỹ thuật, vật tư lắp đặt',
                name: 'Chân đế Camera, Hộp kỹ thuật chống nước IP66 & Vật tư thi công',
                price: 85000,
                oldPrice: 110000,
                discount: 23,
                driveId: '1nwGu7aWHmowjJtfypXwTiUbUfhAwYss0',
                specs: 'Hộp kỹ thuật nhựa ABS chống nắng mưa giúp bảo vệ đầu nối camera gọn đẹp, chân đế gắn tường/gắn cột sơn tĩnh điện chịu lực cao.'
            },
            {
                id: 'sp-28',
                category: 'linh-kien',
                subCategory: 'Thiết bị lưu điện',
                type: 'Thiết bị lưu điện (UPS)',
                name: 'Bộ Lưu Điện (UPS) Chuyên Dụng Cho Camera, Đầu Ghi & Thiết Bị Mạng',
                price: 1250000,
                oldPrice: 1490000,
                discount: 16,
                driveId: '151mR0ac_JeDI7Pard1WyfqEdl8Zhfsm3',
                specs: 'Duy trì hoạt động liên tục cho hệ thống camera giám sát, đầu ghi NVR và modem Wifi khi mất điện lưới, chống sét lan truyền và ổn áp bảo vệ thiết bị.'
            }
        ];

        /* =========================================================================
           3. DỮ LIỆU DANH MỤC BÀI VIẾT TRANG CHỦ (TIN TỨC / KIẾN THỨC)
           ========================================================================= */
        const articles = [
            {
                id: 'art-1',
                type: 'cong-nghe',
                typeLabel: 'Tin tức & Công nghệ mới',
                date: '05/12/2026',
                driveId: '1JT8rWRsMcw-ErkVfOoAqqh0-0mq52HaN',
                title: 'Công nghệ Smart Dual Light trên Camera Dahua WizSense hoạt động thế nào?',
                excerpt: 'Tìm hiểu cơ chế tự động chuyển đổi giữa hồng ngoại và đèn ánh sáng ấm giúp ghi hình có màu sắc nét ban đêm mà không gây chói mắt.',
                content: 'Công nghệ ánh sáng kép thông minh (Smart Dual Light) của Dahua kết hợp hoàn hảo giữa đèn hồng ngoại (IR) và đèn ánh sáng trắng (Warm Light). Ở trạng thái giám sát bình thường ban đêm, camera sử dụng đèn IR giúp tiết kiệm điện và không gây ô nhiễm ánh sáng. Khi thuật toán AI phát hiện con người hoặc phương tiện đi vào vùng bảo vệ, đèn LED ấm lập tức bật sáng để ghi lại toàn bộ hình ảnh màu sắc rõ nét và tự tắt khi đối tượng rời đi.'
            },
            {
                id: 'art-2',
                type: 'huong-dan',
                typeLabel: 'Hướng dẫn & Kỹ thuật',
                date: '28/11/2026',
                driveId: '151mR0ac_JeDI7Pard1WyfqEdl8Zhfsm3',
                title: 'Hướng dẫn chọn Switch PoE và tính toán công suất cấp nguồn cho Camera IP',
                excerpt: 'Kinh nghiệm lựa chọn Switch PoE chuẩn af/at, chế độ truyền xa 250m và lưu ý khi chọn cáp mạng đồng nguyên chất Cat5e/Cat6.',
                content: 'Khi lắp đặt hệ thống Camera IP, việc chọn đúng Switch PoE giúp hệ thống vận hành ổn định, hạn chế hiện tượng camera bị tắt hồng ngoại hoặc mất kết nối ban đêm. Mỗi camera IP tiêu chuẩn cần từ 6W–12W (camera có đèn LED/PTZ cần 15W–25W). Hãy chọn Switch PoE có tổng công suất nguồn dư tối thiểu 20% và ưu tiên sử dụng dây cáp mạng lõi đồng nguyên chất như Dahua DH-PFM920I-5EUN.'
            },
            {
                id: 'art-3',
                type: 'cong-nghe',
                typeLabel: 'Tin tức & Công nghệ mới',
                date: '19/11/2026',
                driveId: '1Yz3TLNxc7m4nMUnsM1fMdTLxk2BYLUzu',
                title: 'Màn hình tương tác Dahua Android 14: Giải pháp phòng họp & giáo dục 4.0',
                excerpt: 'Tích hợp sẵn camera 48MP AI, micro đa hướng và bảng viết cảm ứng mượt mà thay thế hoàn toàn máy chiếu truyền thống.',
                content: 'Dòng màn hình tương tác Dahua DHI-LCH65-MC410-B-S2 kích thước 65 inch độ phân giải 4K mang đến trải nghiệm trình chiếu và họp trực tuyến vượt trội. Nhờ chạy hệ điều hành Android 14 mạnh mẽ, hỗ trợ chia sẻ màn hình không dây từ điện thoại/laptop và bút viết cảm ứng 20 điểm chạm, thiết bị giúp doanh nghiệp và trường học tại Đà Nẵng tối ưu hóa hiệu quả tương tác.'
            },
            {
                id: 'art-4',
                type: 'huong-dan',
                typeLabel: 'Hướng dẫn & Kỹ thuật',
                date: '10/11/2026',
                driveId: '1MKun9xf9fOBu7CR5MwdM5QbmH7WAO3xn',
                title: 'Giải pháp chống trộm chủ động với Dahua Wireless Alarm Hub 2 & Cảm biến rèm',
                excerpt: 'Cách kết hợp bộ điều khiển trung tâm không dây cùng cảm biến chuyển động rèm cửa ARD1611-W bảo vệ an toàn tuyệt đối cho nhà phố.',
                content: 'Hệ thống báo động không dây thế hệ mới của Dahua cho phép lắp đặt nhanh chóng mà không cần đục tường đi dây. Khi kết hợp Alarm Hub 2 với cảm biến rèm cửa không dây ARD1611-W lắp tại ban công hoặc cửa sổ, mọi hành vi đột nhập sẽ được phát hiện ngay từ vòng ngoài, kích hoạt còi hú và gửi thông báo kèm video trực tiếp về điện thoại chủ nhà.'
            }
        ];

        /* =========================================================================
           4. TRẠNG THÁI ỨNG DỤNG & BỘ LỌC SẢN PHẨM
           ========================================================================= */
        let currentCategory = 'all';
        let currentSubCategory = '';
        let currentSearchQuery = '';
        let cart = [];

        const subCategoryMap = {
            'an-ninh': ['Camera giám sát', 'Đầu ghi hình & Lưu trữ', 'Kiểm soát ra vào & Chấm công'],
            'mang': ['Định tuyến & Chuyển mạch', 'Wifi & Kết nối không dây', 'Vật tư & Hạ tầng cáp'],
            'thong-minh': ['Nhà thông minh', 'Văn phòng thông minh'],
            'phan-mem': ['Phần mềm quản lý & Vận hành', 'Thiết kế & Phát triển nền tảng số'],
            'linh-kien': ['Phụ kiện lắp đặt', 'Thiết bị lưu điện']
        };

        function renderSubCategories() {
            const subBar = document.getElementById('subCategoryBar');
            const subs = subCategoryMap[currentCategory];
            if (!subs || subs.length === 0) {
                subBar.classList.add('hidden');
                subBar.innerHTML = '';
                return;
            }
            subBar.classList.remove('hidden');
            subBar.innerHTML = `
                <button type="button" onclick="setSubCategory('')"
                        class="px-2.5 py-1 rounded-md text-[11.5px] font-medium transition ${currentSubCategory === '' ? 'bg-dss-light text-dss-dark border border-dss/40 font-semibold' : 'bg-white text-gray-600 border border-gray-200 hover:border-dss'}">
                    Tất cả nhóm con
                </button>
                ${subs.map(sub => `
                    <button type="button" onclick="setSubCategory('${sub}')"
                            class="px-2.5 py-1 rounded-md text-[11.5px] font-medium transition ${currentSubCategory === sub ? 'bg-dss-light text-dss-dark border border-dss/40 font-semibold' : 'bg-white text-gray-600 border border-gray-200 hover:border-dss'}">
                        ${sub}
                    </button>
                `).join('')}
            `;
        }

        function setSubCategory(sub) {
            currentSubCategory = sub;
            renderSubCategories();
            renderProducts();
        }

        function renderProducts() {
            const grid = document.getElementById('productGrid');
            const statusBar = document.getElementById('searchStatusBar');
            const statusText = document.getElementById('searchStatusText');

            let filtered = products.filter(p => {
                const matchCat = currentCategory === 'all' || p.category === currentCategory;
                const matchSub = !currentSubCategory || p.subCategory === currentSubCategory;
                const q = currentSearchQuery.trim().toLowerCase();
                const matchQuery = !q ||
                    p.name.toLowerCase().includes(q) ||
                    p.type.toLowerCase().includes(q) ||
                    p.subCategory.toLowerCase().includes(q) ||
                    p.specs.toLowerCase().includes(q);
                return matchCat && matchSub && matchQuery;
            });

            if (currentSearchQuery.trim()) {
                statusBar.classList.remove('hidden');
                statusText.textContent = `Tìm thấy ${filtered.length} sản phẩm cho từ khóa "${currentSearchQuery.trim()}"`;
            } else {
                statusBar.classList.add('hidden');
            }

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-2 sm:col-span-3 lg:col-span-4 xl:col-span-5 bg-white rounded-xl border border-gray-200 p-8 text-center">
                        <i class="fa-solid fa-box-open text-3xl text-gray-300 mb-2"></i>
                        <p class="text-sm text-gray-600 font-medium">Không tìm thấy sản phẩm phù hợp với từ khóa của bạn.</p>
                        <button type="button" onclick="resetFilters()" class="mt-3 px-4 py-2 rounded-lg bg-dss text-white text-xs font-semibold">Xem tất cả sản phẩm</button>
                    </div>
                `;
                return;
            }

            grid.innerHTML = filtered.map(p => `
                <article class="flatsome-card relative flex flex-col overflow-hidden h-full">
                    ${p.discount ? `<span class="flatsome-sale-badge">-${p.discount}%</span>` : ''}

                    <!-- Ảnh sản phẩm gọn nét -->
                    <div onclick="openProductDetail('${p.id}')" class="cursor-pointer aspect-square bg-white p-2.5 sm:p-3 flex items-center justify-center border-b border-gray-100 overflow-hidden">
                        <img src="${gdriveImg(p.driveId)}"
                             alt="${p.name}"
                             loading="lazy"
                             onerror="gdriveFallback(this, '${p.driveId}', '${p.name.replace(/'/g, '')}')"
                             class="w-full h-full object-contain hover:scale-105 transition duration-300">
                    </div>

                    <!-- Thông tin sản phẩm: tên hiển thị đầy đủ, không cắt chữ, không tràn viền -->
                    <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between gap-2">
                        <div>
                            <div class="text-[10.5px] sm:text-[11px] text-dss font-semibold leading-tight mb-1 break-words">
                                ${p.subCategory}
                            </div>
                            <h3 onclick="openProductDetail('${p.id}')"
                                class="cursor-pointer text-[12px] sm:text-[13px] font-semibold text-gray-900 hover:text-dss leading-snug break-words whitespace-normal">
                                ${p.name}
                            </h3>
                        </div>

                        <div class="pt-1 space-y-2">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[13px] sm:text-[14.5px] font-extrabold text-red-600">
                                    ${formatVND(p.price)}
                                </span>
                                ${p.oldPrice > 0 ? `<span class="text-[10.5px] sm:text-[11.5px] text-gray-400 line-through">${formatVND(p.oldPrice)}</span>` : ''}
                            </div>

                            <div class="grid grid-cols-2 gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')"
                                        class="py-1.5 px-1.5 rounded-lg bg-dss hover:bg-dss-dark text-white text-[11px] sm:text-xs font-semibold transition text-center">
                                    <i class="fa-solid fa-cart-plus mr-0.5"></i> Mua
                                </button>
                                <button type="button" onclick="openProductDetail('${p.id}')"
                                        class="py-1.5 px-1.5 rounded-lg bg-gray-100 hover:bg-dss-light text-gray-700 hover:text-dss-dark text-[11px] sm:text-xs font-semibold transition text-center">
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `).join('');
        }

        function setCategory(cat) {
            currentCategory = cat;
            currentSubCategory = '';
            document.querySelectorAll('.cat-btn').forEach(btn => {
                const isActive = btn.dataset.cat === cat;
                btn.className = isActive
                    ? 'cat-btn active-cat px-2.5 sm:px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap transition bg-dss text-white'
                    : 'cat-btn px-2.5 sm:px-3 py-1.5 rounded-lg text-[11.5px] sm:text-[12px] font-semibold whitespace-nowrap transition bg-white text-gray-700 border border-gray-200 hover:border-dss hover:text-dss';
            });
            renderSubCategories();
            renderProducts();
        }

        function selectCategoryAndScroll(cat, sub = '') {
            setCategory(cat);
            if (sub) {
                currentSubCategory = sub;
                renderSubCategories();
                renderProducts();
            }
            const el = document.getElementById('san-pham');
            if (el) el.scrollIntoView({ behavior: 'smooth' });
        }

        function resetFilters() {
            currentSearchQuery = '';
            document.getElementById('headerSearchInput').value = '';
            setCategory('all');
        }

        /* =========================================================================
           5. RENDER DANH MỤC BÀI VIẾT TRANG CHỦ
           ========================================================================= */
        function renderArticles(filterType = 'all') {
            const grid = document.getElementById('articlesGrid');
            const list = filterType === 'all' ? articles : articles.filter(a => a.type === filterType);

            grid.innerHTML = list.map(art => `
                <article class="flatsome-card overflow-hidden flex flex-col">
                    <div onclick="openArticleDetail('${art.id}')" class="cursor-pointer aspect-[16/10] bg-gray-100 overflow-hidden">
                        <img src="${gdriveImg(art.driveId)}"
                             alt="${art.title}"
                             loading="lazy"
                             onerror="gdriveFallback(this, '${art.driveId}', 'TIN TUC DSS')"
                             class="w-full h-full object-cover hover:scale-105 transition duration-500">
                    </div>
                    <div class="p-3.5 flex-1 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between gap-2 text-[11px] text-gray-500 mb-1.5">
                                <span class="text-dss font-semibold">${art.typeLabel}</span>
                                <span>${art.date}</span>
                            </div>
                            <h3 onclick="openArticleDetail('${art.id}')" class="cursor-pointer text-sm font-bold text-gray-900 hover:text-dss leading-snug mb-1.5">
                                ${art.title}
                            </h3>
                            <p class="text-xs text-gray-600 leading-relaxed">${art.excerpt}</p>
                        </div>
                        <button type="button" onclick="openArticleDetail('${art.id}')"
                                class="mt-3 text-left text-xs font-semibold text-dss hover:text-dss-dark">
                            Đọc tiếp &rarr;
                        </button>
                    </div>
                </article>
            `).join('');
        }

        function filterArticles(type) {
            document.querySelectorAll('.art-btn').forEach(btn => {
                const isActive = btn.dataset.art === type;
                btn.className = isActive
                    ? 'art-btn px-2.5 py-1 rounded-lg text-[11.5px] font-semibold whitespace-nowrap bg-dss text-white'
                    : 'art-btn px-2.5 py-1 rounded-lg text-[11.5px] font-semibold whitespace-nowrap bg-gray-100 text-gray-700 hover:text-dss';
            });
            renderArticles(type);
        }

        /* =========================================================================
           6. MODAL CHI TIẾT SẢN PHẨM & BÀI VIẾT
           ========================================================================= */
        function openProductDetail(id) {
            const p = products.find(item => item.id === id);
            if (!p) return;
            const modal = document.getElementById('detailModal');
            const body = document.getElementById('detailModalBody');

            body.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative bg-gray-50 rounded-xl p-4 border border-gray-100 flex items-center justify-center aspect-square">
                        ${p.discount ? `<span class="flatsome-sale-badge">-${p.discount}%</span>` : ''}
                        <img src="${gdriveImg(p.driveId)}" alt="${p.name}"
                             onerror="gdriveFallback(this, '${p.driveId}', '${p.name.replace(/'/g, '')}')"
                             class="w-full h-full object-contain">
                    </div>
                    <div class="space-y-3">
                        <div class="text-xs font-semibold text-dss">${p.subCategory} • ${p.type}</div>
                        <h3 class="text-base sm:text-lg font-bold text-gray-900 leading-snug">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5">
                            <span class="text-xl font-extrabold text-red-600">${formatVND(p.price)}</span>
                            ${p.oldPrice > 0 ? `<span class="text-sm text-gray-400 line-through">${formatVND(p.oldPrice)}</span>` : ''}
                        </div>
                        <div class="text-xs sm:text-sm text-gray-600 leading-relaxed bg-gray-50 p-3 rounded-lg border border-gray-100">
                            <strong class="text-gray-800 block mb-1">Thông số & Tính năng nổi bật:</strong>
                            ${p.specs}
                        </div>
                        <ul class="text-xs text-gray-600 space-y-1">
                            <li><i class="fa-solid fa-check text-dss mr-1.5"></i>Sản phẩm chính hãng, bảo hành tại DSS Đà Nẵng</li>
                            <li><i class="fa-solid fa-check text-dss mr-1.5"></i>Hỗ trợ giao hàng & lắp đặt tận nơi tại Đà Nẵng</li>
                        </ul>
                        <div class="flex flex-wrap gap-2 pt-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();"
                                    class="flex-1 py-2.5 px-4 rounded-lg bg-dss hover:bg-dss-dark text-white text-xs sm:text-sm font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
                            </button>
                            <button type="button" onclick="closeDetailModal(); prefillQuote('${p.name.replace(/'/g, '')}');"
                                    class="flex-1 py-2.5 px-4 rounded-lg bg-dss-light hover:bg-dss text-dss-dark hover:text-white text-xs sm:text-sm font-bold transition">
                                Nhận báo giá nhanh
                            </button>
                        </div>
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function openArticleDetail(id) {
            const art = articles.find(a => a.id === id);
            if (!art) return;
            const modal = document.getElementById('detailModal');
            const body = document.getElementById('detailModalBody');

            body.innerHTML = `
                <div class="space-y-3.5">
                    <div class="text-xs font-semibold text-dss">${art.typeLabel} • ${art.date}</div>
                    <h3 class="text-lg sm:text-xl font-bold text-gray-900 leading-snug">${art.title}</h3>
                    <div class="rounded-xl overflow-hidden bg-gray-100 max-h-72 flex items-center justify-center">
                        <img src="${gdriveImg(art.driveId)}" alt="${art.title}"
                             onerror="gdriveFallback(this, '${art.driveId}', 'DSS DA NANG')"
                             class="w-full h-full object-cover">
                    </div>
                    <p class="text-sm text-gray-700 leading-relaxed">${art.content}</p>
                    <div class="p-3.5 rounded-lg bg-dss-light text-xs sm:text-sm text-dss-darker">
                        Cần tư vấn kỹ thuật chuyên sâu hoặc nhận tài liệu cấu hình? Liên hệ ngay <strong>Công ty TNHH Công nghệ DSS Đà Nẵng</strong> qua Hotline/Zalo <strong>0948.988.112</strong>.
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeDetailModal() {
            const modal = document.getElementById('detailModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /* =========================================================================
           7. GIỎ HÀNG TƯƠNG TÁC (THÊM, SỬA SỐ LƯỢNG, XÓA, GỬI ĐƠN)
           ========================================================================= */
        function addToCart(productId) {
            const prod = products.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(c => c.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast(`Đã thêm "${prod.name}" vào giỏ hàng.`);
        }

        function changeCartQty(productId, delta) {
            const item = cart.find(c => c.id === productId);
            if (!item) return;
            item.qty += delta;
            if (item.qty <= 0) {
                cart = cart.filter(c => c.id !== productId);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalPrice = cart.reduce((sum, i) => sum + (i.price * i.qty), 0);

            document.getElementById('cartCountBadge').textContent = totalQty;
            document.getElementById('cartDrawerCount').textContent = totalQty;
            document.getElementById('cartTotalPrice').textContent = totalPrice > 0 ? formatVND(totalPrice) : 'Liên hệ báo giá';

            const container = document.getElementById('cartItemsContainer');
            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 text-gray-400">
                        <i class="fa-solid fa-cart-shopping text-3xl mb-2"></i>
                        <p class="text-xs sm:text-sm">Giỏ hàng của bạn đang trống.</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex gap-2.5 p-2.5 rounded-lg border border-gray-100 bg-gray-50/70">
                    <img src="${gdriveImg(item.driveId)}" alt="${item.name}"
                         onerror="gdriveFallback(this, '${item.driveId}', 'DSS')"
                         class="w-14 h-14 rounded bg-white object-contain p-1 border border-gray-100 shrink-0">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-semibold text-gray-900 leading-snug break-words">${item.name}</div>
                        <div class="text-xs font-bold text-red-600 mt-1">${formatVND(item.price)}</div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-white border border-gray-200 text-xs font-bold hover:bg-gray-100">-</button>
                            <span class="text-xs font-bold w-5 text-center">${item.qty}</span>
                            <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-white border border-gray-200 text-xs font-bold hover:bg-gray-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function checkoutFromCart() {
            if (cart.length === 0) {
                showToast('Vui lòng thêm ít nhất 1 sản phẩm trước khi gửi yêu cầu.');
                return;
            }
            const summary = cart.map(i => `${i.name} (SL: ${i.qty})`).join('; ');
            closeCart();
            prefillQuote(`Đặt hàng / Báo giá giỏ hàng: ${summary}`);
        }

        /* =========================================================================
           8. BANNER SLIDER TỰ ĐỘNG TRƯỢT 3 GIÂY & HỖ TRỢ VUỐT CẢM ỨNG MOBILE
           ========================================================================= */
        let currentSlide = 0;
        const totalSlides = 2;
        let sliderTimer = null;

        function updateSlider() {
            const track = document.getElementById('sliderTrack');
            track.style.transform = `translateX(-${currentSlide * 100}%)`;
            document.querySelectorAll('.slider-dot').forEach((dot, idx) => {
                if (idx === currentSlide) {
                    dot.classList.add('w-6', 'bg-dss');
                    dot.classList.remove('w-2', 'bg-gray-300');
                } else {
                    dot.classList.remove('w-6', 'bg-dss');
                    dot.classList.add('w-2', 'bg-gray-300');
                }
            });
        }

        function nextSlide() {
            currentSlide = (currentSlide + 1) % totalSlides;
            updateSlider();
        }

        function prevSlide() {
            currentSlide = (currentSlide - 1 + totalSlides) % totalSlides;
            updateSlider();
        }

        function goToSlide(idx) {
            currentSlide = idx;
            updateSlider();
            restartSliderTimer();
        }

        function restartSliderTimer() {
            if (sliderTimer) clearInterval(sliderTimer);
            sliderTimer = setInterval(nextSlide, 3000); // Tự trượt đúng 3 giây
        }

        /* =========================================================================
           9. FORM BÁO GIÁ, THÔNG BÁO TOAST & ĐIỀU KHIỂN DRAWER
           ========================================================================= */
        let toastTimeout = null;
        function showToast(msg) {
            const box = document.getElementById('toastBox');
            document.getElementById('toastMessage').textContent = msg;
            box.classList.remove('translate-x-[130%]');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                box.classList.add('translate-x-[130%]');
            }, 3500);
        }

        function prefillQuote(text) {
            const noteEl = document.getElementById('qNote');
            noteEl.value = text;
            const formSec = document.getElementById('bao-gia-nhanh');
            if (formSec) formSec.scrollIntoView({ behavior: 'smooth' });
            setTimeout(() => document.getElementById('qName').focus(), 450);
        }

        function openMobileMenu() {
            document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
            document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
        }
        function closeMobileMenu() {
            document.getElementById('mobileDrawerOverlay').classList.add('hidden');
            document.getElementById('mobileDrawer').classList.add('-translate-x-full');
        }

        function openCart() {
            document.getElementById('cartOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }
        function closeCart() {
            document.getElementById('cartOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        /* =========================================================================
           10. KHỞI TẠO SỰ KIỆN KHI TRANG TẢI XONG
           ========================================================================= */
        document.addEventListener('DOMContentLoaded', () => {
            // Render sản phẩm, bài viết & giỏ hàng ban đầu
            renderProducts();
            renderArticles('all');
            updateCartUI();
            restartSliderTimer();

            // Sự kiện nút lọc danh mục sản phẩm
            document.querySelectorAll('.cat-btn').forEach(btn => {
                btn.addEventListener('click', () => setCategory(btn.dataset.cat));
            });

            // Sự kiện tìm kiếm ở hàng trên
            document.getElementById('headerSearchForm').addEventListener('submit', (e) => {
                e.preventDefault();
                currentSearchQuery = document.getElementById('headerSearchInput').value;
                renderProducts();
                document.getElementById('san-pham').scrollIntoView({ behavior: 'smooth' });
            });

            // Sự kiện Slider nút & vuốt cảm ứng trên điện thoại
            document.getElementById('prevSlideBtn').addEventListener('click', () => { prevSlide(); restartSliderTimer(); });
            document.getElementById('nextSlideBtn').addEventListener('click', () => { nextSlide(); restartSliderTimer(); });

            const heroSlider = document.getElementById('heroSlider');
            let touchStartX = 0;
            heroSlider.addEventListener('touchstart', (e) => { touchStartX = e.changedTouches[0].screenX; }, { passive: true });
            heroSlider.addEventListener('touchend', (e) => {
                const diff = touchStartX - e.changedTouches[0].screenX;
                if (Math.abs(diff) > 40) {
                    if (diff > 0) nextSlide();
                    else prevSlide();
                    restartSliderTimer();
                }
            }, { passive: true });

            // Sự kiện Drawer Menu & Giỏ hàng
            document.getElementById('mobileMenuOpenBtn').addEventListener('click', openMobileMenu);
            document.getElementById('mobileMenuCloseBtn').addEventListener('click', closeMobileMenu);
            document.getElementById('mobileDrawerOverlay').addEventListener('click', closeMobileMenu);

            document.getElementById('openCartBtn').addEventListener('click', openCart);
            document.getElementById('closeCartBtn').addEventListener('click', closeCart);
            document.getElementById('cartOverlay').addEventListener('click', closeCart);

            // Đóng modal khi click ra ngoài vùng nội dung
            document.getElementById('detailModal').addEventListener('click', (e) => {
                if (e.target.id === 'detailModal') closeDetailModal();
            });

            // Xử lý gửi Form báo giá trang chủ
            document.getElementById('quoteForm').addEventListener('submit', (e) => {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                showToast(`Cảm ơn ${name}! DSS Đà Nẵng đã tiếp nhận yêu cầu và sẽ gọi lại số ${phone} trong ít phút.`);
                e.target.reset();
            });
        });
    </script>
</body>
</html>

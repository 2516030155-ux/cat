<!DOCTYPE html>
<html lang="vi" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hương Vị Việt - Tinh Hoa Ẩm Thực Đường Phố</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400..900;1,400..900&family=Plus+Jakarta+Sans:ital,wght@0,200..800;1,200..800&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brandCream: '#FFFBF1',
                        brandGreen: '#2D5A27',
                        brandRed: '#CD5C5C',
                        brandDark: '#1E251C',
                    },
                    fontFamily: {
                        title: ['"Playfair Display"', 'serif'],
                        sans: ['"Plus Jakarta Sans"', 'sans-serif'],
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #FFFBF1;
            font-family: 'Plus Jakarta Sans', sans-serif;
        }
        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #FFFBF1;
        }
        ::-webkit-scrollbar-thumb {
            background: #2D5A27;
            border-radius: 4px;
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="text-brandDark overflow-x-hidden">

    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md shadow-sm border-b border-brandGreen/10 transition-all duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-20">
                <div class="flex items-center gap-3 cursor-pointer" onclick="window.scrollTo({top: 0, behavior: 'smooth'})">
                    <div class="bg-brandGreen p-2.5 rounded-full text-white flex items-center justify-center shadow-md">
                        <i class="fa-solid fa-bowl-hot text-xl animate-bounce"></i>
                    </div>
                    <div>
                        <span class="font-title text-2xl font-bold text-brandGreen tracking-wide block">Hương Vị Việt</span>
                        <span class="text-xs tracking-widest text-brandRed font-bold uppercase block -mt-1">Ẩm thực truyền thống</span>
                    </div>
                </div>

                <div class="hidden md:flex flex-1 max-w-md mx-8 relative">
                    <input type="text" id="globalSearch" placeholder="Tìm kiếm món Việt ngon..." 
                        class="w-full bg-brandCream/50 border border-brandGreen/20 rounded-full py-2 px-5 pl-12 focus:outline-none focus:ring-2 focus:ring-brandGreen/40 focus:border-brandGreen transition-all text-sm">
                    <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 text-brandGreen/60"></i>
                </div>

                <nav class="flex items-center gap-6">
                    <a href="#menu-section" class="hidden sm:inline-block text-sm font-semibold text-brandDark hover:text-brandGreen transition-colors">Thực Đơn</a>
                    <a href="#about-section" class="hidden sm:inline-block text-sm font-semibold text-brandDark hover:text-brandGreen transition-colors">Về Chúng Tôi</a>
                    <a href="#footer-section" class="hidden sm:inline-block text-sm font-semibold text-brandDark hover:text-brandGreen transition-colors">Liên Hệ</a>
                    
                    <button id="cartBtn" class="relative bg-brandCream hover:bg-brandGreen hover:text-white text-brandGreen p-3 rounded-full transition-all duration-300 shadow-sm flex items-center justify-center">
                        <i class="fa-solid fa-shopping-bag text-lg"></i>
                        <span id="cartCount" class="absolute -top-1 -right-1 bg-brandRed text-white text-xs font-bold w-5 h-5 rounded-full flex items-center justify-center border-2 border-white scale-100 transition-all">0</span>
                    </button>
                </nav>
            </div>
        </div>
    </header>

    <div class="md:hidden p-4 bg-brandCream border-b border-brandGreen/10">
        <div class="relative">
            <input type="text" id="mobileSearch" placeholder="Tìm kiếm món Việt ngon..." 
                class="w-full bg-white border border-brandGreen/20 rounded-full py-2.5 px-5 pl-12 focus:outline-none focus:ring-2 focus:ring-brandGreen/40 text-sm">
            <i class="fa-solid fa-magnifying-glass absolute left-4 top-1/2 -translate-y-1/2 text-brandGreen/60"></i>
        </div>
    </div>

    <section class="relative bg-gradient-to-b from-brandCream via-white to-brandCream pt-8 pb-16 px-4 overflow-hidden">
        <div class="max-w-7xl mx-auto lg:grid lg:grid-cols-12 lg:gap-8 items-center">
            <div class="lg:col-span-6 space-y-6 text-center lg:text-left z-10 relative">
                <span class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-brandRed/10 text-brandRed font-bold text-xs uppercase tracking-wider">
                    <i class="fa-solid fa-fire text-xs"></i> Đắt hàng tuần này
                </span>
                <h1 class="font-title text-4xl sm:text-5xl lg:text-6xl font-bold text-brandGreen leading-tight">
                    Đậm Đà Hương Vị <br class="hidden sm:inline"><span class="text-brandRed">Bản Sắc Quê Hương</span>
                </h1>
                <p class="text-gray-600 max-w-xl mx-auto lg:mx-0 text-base sm:text-lg">
                    Hương Vị Việt mang đến bàn ăn của bạn những tuyệt phẩm ẩm thực tinh tế từ khắp ba miền đất nước, chuẩn bị bởi những đầu bếp nặng lòng với di sản quê nhà.
                </p>
                <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                    <a href="#menu-section" class="bg-brandGreen hover:bg-brandGreen/90 text-white font-bold px-8 py-4 rounded-full shadow-lg hover:shadow-xl transition-all duration-300 flex items-center justify-center gap-2 text-base">
                        Khám phá thực đơn <i class="fa-solid fa-arrow-right"></i>
                    </a>
                </div>
            </div>
            
            <div class="lg:col-span-6 mt-12 lg:mt-0 relative flex justify-center">
                <div class="relative w-72 h-72 sm:w-96 sm:h-96 md:w-[450px] md:h-[450px] rounded-full overflow-hidden border-8 border-brandGreen/20 shadow-2xl">
                    <img src="https://images.unsplash.com/photo-1582878826629-29b7ad1cdc43?q=80&w=1000&auto=format&fit=crop" 
                         alt="Phở bò đặc biệt" class="w-full h-full object-cover">
                    <div class="absolute bottom-6 left-6 bg-white/90 backdrop-blur-md border border-brandGreen/20 p-4 rounded-2xl shadow-lg flex items-center gap-3">
                        <div class="bg-brandRed/20 text-brandRed p-2 rounded-full"><i class="fa-solid fa-medal"></i></div>
                        <div>
                            <p class="text-xs text-gray-500 font-bold">Lựa chọn hàng đầu</p>
                            <p class="font-bold text-brandGreen">Phở Bò Gốc Hà Nội</p>
                        </div>
                    </div>
                </div>
                <div class="absolute -top-6 -right-6 w-32 h-32 bg-brandRed/10 rounded-full blur-2xl z-0"></div>
                <div class="absolute -bottom-6 -left-6 w-48 h-48 bg-brandGreen/10 rounded-full blur-3xl z-0"></div>
            </div>
        </div>
    </section>

    <section class="bg-brandGreen text-white py-6">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-1 sm:grid-cols-3 gap-6 text-center divide-y sm:divide-y-0 sm:divide-x divide-white/20">
            <div class="flex flex-col sm:flex-row items-center justify-center gap-3 py-3 sm:py-0">
                <i class="fa-solid fa-truck-fast text-2xl text-brandCream"></i>
                <div class="text-left">
                    <h4 class="font-bold text-sm uppercase tracking-wider text-brandCream">Giao hàng siêu tốc</h4>
                    <p class="text-xs text-brandCream/80">Trong vòng 30 phút nóng hổi</p>
                </div>
            </div>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-3 py-3 sm:py-0">
                <i class="fa-solid fa-shield-halved text-2xl text-brandCream"></i>
                <div class="text-left">
                    <h4 class="font-bold text-sm uppercase tracking-wider text-brandCream">Thanh toán an toàn</h4>
                    <p class="text-xs text-brandCream/80">Chuyển khoản, Ví điện tử hoặc COD</p>
                </div>
            </div>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-3 py-3 sm:py-0">
                <i class="fa-solid fa-crown text-2xl text-brandCream"></i>
                <div class="text-left">
                    <h4 class="font-bold text-sm uppercase tracking-wider text-brandCream">Ưu đãi thành viên</h4>
                    <p class="text-xs text-brandCream/80">Giảm giá 10% cho đơn hàng đầu tiên</p>
                </div>
            </div>
        </div>
    </section>

    <section id="menu-section" class="py-16 px-4 max-w-7xl mx-auto">
        <div class="text-center space-y-3 mb-12">
            <p class="text-brandRed font-bold text-sm tracking-widest uppercase">Món Ngon Mỗi Ngày</p>
            <h2 class="font-title text-3xl sm:text-4xl lg:text-5xl font-bold text-brandGreen">Thực Đơn Tinh Hoa</h2>
            <div class="w-24 h-1 bg-brandRed mx-auto rounded-full"></div>
        </div>

        <div class="flex overflow-x-auto pb-4 gap-3 no-scrollbar justify-start md:justify-center scroll-smooth mb-10">
            <button onclick="filterCategory('all')" id="cat-all" class="category-btn px-6 py-3 rounded-full font-bold text-sm whitespace-nowrap transition-all duration-300 flex items-center gap-2 shadow-sm bg-brandGreen text-white">
                <i class="fa-solid fa-utensils"></i> Tất cả món
            </button>
            <button onclick="filterCategory('noodles')" id="cat-noodles" class="category-btn px-6 py-3 rounded-full font-bold text-sm whitespace-nowrap transition-all duration-300 flex items-center gap-2 shadow-sm bg-white hover:bg-brandCream border border-brandGreen/10 text-brandDark">
                <i class="fa-solid fa-bowl-rice"></i> Món Bún/Phở
            </button>
            <button onclick="filterCategory('rice')" id="cat-rice" class="category-btn px-6 py-3 rounded-full font-bold text-sm whitespace-nowrap transition-all duration-300 flex items-center gap-2 shadow-sm bg-white hover:bg-brandCream border border-brandGreen/10 text-brandDark">
                <i class="fa-solid fa-plate-wheat"></i> Món Cơm
            </button>
            <button onclick="filterCategory('snacks')" id="cat-snacks" class="category-btn px-6 py-3 rounded-full font-bold text-sm whitespace-nowrap transition-all duration-300 flex items-center gap-2 shadow-sm bg-white hover:bg-brandCream border border-brandGreen/10 text-brandDark">
                <i class="fa-solid fa-egg"></i> Đồ Ăn Vặt
            </button>
            <button onclick="filterCategory('drinks')" id="cat-drinks" class="category-btn px-6 py-3 rounded-full font-bold text-sm whitespace-nowrap transition-all duration-300 flex items-center gap-2 shadow-sm bg-white hover:bg-brandCream border border-brandGreen/10 text-brandDark">
                <i class="fa-solid fa-glass-water"></i> Giải Khát
            </button>
        </div>

        <div id="productsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-8">
            </div>
    </section>

    <section id="about-section" class="bg-brandCream py-16 px-4 border-y border-brandGreen/10">
        <div class="max-w-7xl mx-auto lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div class="space-y-6">
                <p class="text-brandRed font-bold text-sm tracking-widest uppercase">Trải nghiệm đặc quyền</p>
                <h2 class="font-title text-3xl sm:text-4xl font-bold text-brandGreen">Tại sao nên chọn chúng tôi?</h2>
                <p class="text-gray-600">
                    Hương Vị Việt không chỉ phục vụ thức ăn ngon, chúng tôi gìn giữ ký ức và tâm hồn quê hương Việt trong từng gia vị. Sự tỉ mỉ trong khâu tuyển lựa nguyên liệu và chế biến nguyên bản là lời cam kết của chúng tôi.
                </p>
                <div class="space-y-4">
                    <div class="flex gap-4">
                        <div class="bg-brandGreen text-white w-12 h-12 rounded-2xl flex items-center justify-center shrink-0 shadow-md">
                            <i class="fa-solid fa-seedling text-lg"></i>
                        </div>
                        <div>
                            <h4 class="font-bold text-brandGreen text-lg">Nguồn nguyên liệu sạch</h4>
                            <p class="text-sm text-gray-500">Rau hữu cơ chuẩn VietGAP từ Đà Lạt, thịt tươi chuẩn kiểm dịch mỗi ngày.</p>
                        </div>
                    </div>
                    <div class="flex gap-4">
                        <div class="bg-brandGreen text-white w-12 h-12 rounded-2xl flex items-center justify-center shrink-0 shadow-md">
                            <i class="fa-solid fa-fire text-lg"></i>
                        </div>
                        <div>
                            <h4 class="font-bold text-brandGreen text-lg">Nước dùng chuẩn cốt gia truyền</h4>
                            <p class="text-sm text-gray-500">Ninh xương liên tục 12 tiếng cùng thảo quả nướng, tạo ngọt tự nhiên không phụ gia hóa học.</p>
                        </div>
                    </div>
                </div>
            </div>
            <div class="mt-12 lg:mt-0 grid grid-cols-2 gap-4">
                <div class="space-y-4">
                    <img src="https://images.unsplash.com/photo-1534422298391-e4f8c172dddb?q=80&w=600&auto=format&fit=crop" alt="Gỏi cuốn" class="rounded-2xl shadow-md w-full h-48 object-cover">
                    <img src="https://images.unsplash.com/photo-1600454021970-351feb4a2141?q=80&w=600&auto=format&fit=crop" alt="Bánh mì" class="rounded-2xl shadow-md w-full h-64 object-cover">
                </div>
                <div class="space-y-4 pt-8">
                    <img src="https://images.unsplash.com/photo-1544025162-d76694265947?q=80&w=600&auto=format&fit=crop" alt="Bún chả" class="rounded-2xl shadow-md w-full h-64 object-cover">
                    <img src="https://images.unsplash.com/photo-1490645935967-10de6ba17061?q=80&w=600&auto=format&fit=crop" alt="Cơm tấm" class="rounded-2xl shadow-md w-full h-48 object-cover">
                </div>
            </div>
        </div>
    </section>

    <div id="cartDrawer" class="fixed inset-0 z-50 overflow-hidden pointer-events-none hidden">
        <div class="absolute inset-0 bg-brandDark/50 backdrop-blur-sm pointer-events-auto transition-opacity duration-500 opacity-0" id="cartOverlay"></div>
        <div class="absolute inset-y-0 right-0 max-w-full flex">
            <div class="w-screen max-w-md bg-white shadow-2xl pointer-events-auto flex flex-col transform translate-x-full transition-transform duration-500 ease-in-out" id="cartPanel">
                <div class="p-6 border-b border-gray-100 flex items-center justify-between bg-brandCream">
                    <div class="flex items-center gap-2 text-brandGreen">
                        <i class="fa-solid fa-basket-shopping text-xl"></i>
                        <h2 class="text-xl font-bold font-title">Giỏ hàng của bạn</h2>
                    </div>
                    <button id="closeCartBtn" class="text-gray-400 hover:text-brandRed p-2 rounded-full hover:bg-gray-100 transition-colors">
                        <i class="fa-solid fa-xmark text-lg"></i>
                    </button>
                </div>

                <div class="flex-1 overflow-y-auto p-6 space-y-4" id="cartItemsList">
                    </div>

                <div class="p-6 border-t border-gray-100 bg-brandCream/50 space-y-4">
                    <div class="flex justify-between items-center text-lg font-bold">
                        <span class="text-gray-600">Tổng cộng:</span>
                        <span class="text-brandRed text-2xl" id="cartTotalSum">0đ</span>
                    </div>
                    <div class="grid grid-cols-1 gap-3">
                        <button onclick="openCheckoutModal()" class="w-full bg-brandGreen hover:bg-brandGreen/90 text-white font-bold py-3.5 rounded-xl transition-all duration-300 shadow-md flex items-center justify-center gap-2">
                            Tiến hành thanh toán <i class="fa-solid fa-credit-card"></i>
                        </button>
                        <button onclick="clearCart()" class="text-sm font-semibold text-brandRed hover:underline py-1 text-center">Xóa toàn bộ giỏ hàng</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <div id="checkoutModal" class="fixed inset-0 z-50 flex items-center justify-center hidden p-4">
        <div class="absolute inset-0 bg-brandDark/60 backdrop-blur-sm" onclick="closeCheckoutModal()"></div>
        <div class="bg-white rounded-3xl shadow-2xl max-w-lg w-full z-10 overflow-hidden border border-brandGreen/10 transform scale-95 transition-transform duration-300" id="checkoutPanel">
            <div class="bg-brandGreen text-white p-6 flex justify-between items-center">
                <div>
                    <h3 class="font-title text-2xl font-bold">Đặt Hàng Giao Ngay</h3>
                    <p class="text-xs text-brandCream/80 mt-1">Vui lòng điền thông tin giao nhận món ăn</p>
                </div>
                <button onclick="closeCheckoutModal()" class="text-white/80 hover:text-white bg-white/10 hover:bg-white/20 p-2 rounded-full transition-all">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <form id="checkoutForm" onsubmit="submitOrder(event)" class="p-6 space-y-4">
                <div>
                    <label class="block text-sm font-bold text-gray-700 mb-1.5">Họ và tên người nhận</label>
                    <input type="text" required id="custName" class="w-full bg-brandCream/30 border border-brandGreen/20 rounded-xl py-2.5 px-4 focus:ring-2 focus:ring-brandGreen/40 focus:outline-none" placeholder="Nguyễn Văn A">
                </div>
                <div>
                    <label class="block text-sm font-bold text-gray-700 mb-1.5">Số điện thoại liên lạc</label>
                    <input type="tel" required id="custPhone" class="w-full bg-brandCream/30 border border-brandGreen/20 rounded-xl py-2.5 px-4 focus:ring-2 focus:ring-brandGreen/40 focus:outline-none" placeholder="09xxxxxxxx">
                </div>
                <div>
                    <label class="block text-sm font-bold text-gray-700 mb-1.5">Địa chỉ giao hàng</label>
                    <textarea required id="custAddress" rows="2" class="w-full bg-brandCream/30 border border-brandGreen/20 rounded-xl py-2.5 px-4 focus:ring-2 focus:ring-brandGreen/40 focus:outline-none" placeholder="Số nhà, Tên đường..."></textarea>
                </div>
                <div>
                    <label class="block text-sm font-bold text-gray-700 mb-1.5">Phương thức thanh toán</label>
                    <div class="grid grid-cols-2 gap-3">
                        <label class="border-2 border-brandGreen rounded-xl p-3 flex items-center justify-between cursor-pointer bg-brandCream/40" id="payCODLabel">
                            <div class="flex items-center gap-2">
                                <i class="fa-solid fa-money-bill-wave text-brandGreen"></i>
                                <span class="text-xs font-bold">Tiền mặt (COD)</span>
                            </div>
                            <input type="radio" checked name="paymentMethod" value="COD" onchange="togglePaymentSelection()" class="accent-brandGreen">
                        </label>
                        <label class="border-2 border-transparent hover:border-brandGreen/40 rounded-xl p-3 flex items-center justify-between cursor-pointer bg-gray-50" id="payBankLabel">
                            <div class="flex items-center gap-2">
                                <i class="fa-solid fa-qrcode text-brandGreen"></i>
                                <span class="text-xs font-bold">Chuyển khoản QR</span>
                            </div>
                            <input type="radio" name="paymentMethod" value="BANK" onchange="togglePaymentSelection()" class="accent-brandGreen">
                        </label>
                    </div>
                </div>

                <div id="bankQRSection" class="hidden bg-brandCream/80 border border-brandGreen/20 p-3 rounded-xl text-center">
                    <p class="text-xs font-bold text-brandGreen"><i class="fa-solid fa-info-circle"></i> Mã QR thanh toán chính xác sẽ hiện ra sau khi bạn bấm nút "Xác nhận đặt hàng" ở dưới.</p>
                </div>

                <div class="pt-4 border-t border-gray-100 flex justify-between items-center">
                    <div>
                        <p class="text-xs text-gray-500 font-semibold">Tổng thanh toán</p>
                        <p class="text-brandRed font-bold text-xl" id="checkoutSum">0đ</p>
                    </div>
                    <button type="submit" class="bg-brandRed hover:bg-brandRed/90 text-white font-bold px-8 py-3 rounded-xl shadow-lg transition-all duration-300">
                        Xác nhận đặt hàng
                    </button>
                </div>
            </form>
        </div>
    </div>

    <div id="successModal" class="fixed inset-0 z-50 flex items-center justify-center hidden p-4 overflow-y-auto">
        <div class="absolute inset-0 bg-brandDark/60 backdrop-blur-sm"></div>
        <div class="bg-white rounded-3xl shadow-2xl max-w-md w-full p-6 z-10 text-center border border-brandGreen/10 space-y-4 max-h-[90vh] overflow-y-auto no-scrollbar">
            <div class="bg-brandGreen/10 text-brandGreen w-14 h-14 rounded-full flex items-center justify-center mx-auto text-2xl shadow-inner">
                <i class="fa-solid fa-circle-check animate-pulse"></i>
            </div>
            <div class="space-y-1">
                <h3 class="font-title text-2xl font-bold text-brandGreen">Đặt hàng thành công!</h3>
                <p class="text-gray-500 text-xs" id="successSubMessage">Cảm ơn bạn đã lựa chọn Hương Vị Việt.</p>
            </div>

            <div id="dynamicQRContainer" class="hidden bg-brandCream p-4 rounded-2xl border border-brandGreen/10 space-y-2">
                <p class="text-xs font-bold text-brandGreen uppercase tracking-wider"><i class="fa-solid fa-qrcode animate-bounce"></i> Quét mã VietQR để thanh toán</p>
                <div class="inline-block bg-white p-2 rounded-xl border border-gray-200 shadow-sm">
                    <img id="dynamicQRImg" src="" alt="Mã VietQR thanh toán" class="w-48 h-48 mx-auto object-contain">
                </div>
                <p class="text-[10px] text-gray-500 italic">Mã QR tự động điền số tiền và nội dung. Sau khi quét và chuyển khoản thành công, đơn hàng của bạn sẽ được tự động xử lý.</p>
            </div>

            <div class="bg-brandCream p-4 rounded-xl border border-brandGreen/10 text-left text-xs space-y-2">
                <p><strong>Mã đơn hàng:</strong> <span class="text-brandRed" id="orderIdTag">HVV-123456</span></p>
                <p><strong>Người nhận:</strong> <span id="successName">Nguyễn Văn A</span></p>
                <p><strong>Số điện thoại:</strong> <span id="successPhone">0987654321</span></p>
                <p><strong>Địa chỉ:</strong> <span id="successAddress">Số nhà 1, Hà Nội</span></p>
                <p><strong>Tổng thanh toán:</strong> <span class="text-brandRed font-bold" id="successTotal">0đ</span></p>
            </div>
            <button onclick="closeSuccessModal()" class="w-full bg-brandGreen hover:bg-brandGreen/90 text-white font-bold py-3 rounded-xl shadow-lg transition-colors text-sm">
                Tiếp tục mua hàng
            </button>
        </div>
    </div>

    <div id="toastContainer" class="fixed bottom-6 right-6 z-50 space-y-3"></div>

    <footer id="footer-section" class="bg-brandDark text-brandCream pt-16 pb-8 border-t-4 border-brandRed">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
            <div class="space-y-4">
                <div class="flex items-center gap-3">
                    <div class="bg-brandCream p-2 rounded-full text-brandGreen flex items-center justify-center">
                        <i class="fa-solid fa-bowl-hot text-xl"></i>
                    </div>
                    <span class="font-title text-2xl font-bold text-brandCream tracking-wide block">Hương Vị Việt</span>
                </div>
                <p class="text-xs text-brandCream/70 leading-relaxed">
                    Nơi hội tụ di sản ẩm thực ba miền truyền thống, đem đến những bữa ăn ấm cúng, đậm đà bản sắc gia đình Việt.
                </p>
            </div>
            <div class="space-y-4">
                <h4 class="font-bold text-brandRed tracking-widest text-sm uppercase">Khám phá nhanh</h4>
                <ul class="text-xs text-brandCream/80 space-y-2.5">
                    <li><a href="#menu-section" class="hover:text-brandRed transition-colors">Thực đơn đầy đủ</a></li>
                    <li><a href="#about-section" class="hover:text-brandRed transition-colors">Tìm hiểu nguồn gốc</a></li>
                </ul>
            </div>
            <div class="space-y-4">
                <h4 class="font-bold text-brandRed tracking-widest text-sm uppercase">Thời gian làm việc</h4>
                <ul class="text-xs text-brandCream/80 space-y-2.5">
                    <li>Thứ 2 - Chủ Nhật: 07:00 - 22:30</li>
                    <li>Hotline hỗ trợ: <strong>024.123.4567</strong></li>
                </ul>
            </div>
            <div class="space-y-4">
                <h4 class="font-bold text-brandRed tracking-widest text-sm uppercase">Kết nối</h4>
                <div class="flex gap-3 text-lg">
                    <a href="#" class="bg-white/10 hover:bg-brandGreen w-10 h-10 rounded-full flex items-center justify-center transition-colors"><i class="fa-brands fa-facebook"></i></a>
                    <a href="#" class="bg-white/10 hover:bg-brandGreen w-10 h-10 rounded-full flex items-center justify-center transition-colors"><i class="fa-brands fa-instagram"></i></a>
                </div>
                <p class="text-[10px] text-brandCream/50">Copyright © 2026 Hương Vị Việt.</p>
            </div>
        </div>
    </footer>

    <script>
        const products = [
            { id: 'p1', name: 'Phở Bò Đặc Biệt', category: 'noodles', desc: 'Nước dùng trong, đậm đà, thịt bò mềm.', price: 65000, image: 'https://images.unsplash.com/photo-1582878826629-29b7ad1cdc43?q=80&w=600&auto=format&fit=crop', badge: 'Bán Chạy' },
            { id: 'p2', name: 'Bánh Mì Sài Gòn', category: 'snacks', desc: 'Giòn rụm, đầy đặn, chuẩn vị truyền thống.', price: 25000, image: 'https://images.unsplash.com/photo-1600454021970-351feb4a2141?q=80&w=600&auto=format&fit=crop', badge: 'Món Tiêu Biểu' },
            { id: 'p3', name: 'Gỏi Cuốn Tôm Thịt (4 Cái)', category: 'snacks', desc: 'Tươi ngon, thanh mát, sốt chấm đậm đà béo ngậy.', price: 40000, image: 'https://images.unsplash.com/photo-1534422298391-e4f8c172dddb?q=80&w=600&auto=format&fit=crop', badge: 'Thanh Đạm' },
            { id: 'p4', name: 'Bún Chả Hà Nội', category: 'noodles', desc: 'Thịt nướng thơm lừng, nước chấm vừa miệng kèm đu đủ.', price: 55000, image: 'https://images.unsplash.com/photo-1544025162-d76694265947?q=80&w=600&auto=format&fit=crop', badge: 'Đặc Sản' },
            { id: 'p5', name: 'Cơm Tấm Sườn Nướng', category: 'rice', desc: 'Sườn nướng mật ong mềm, cơm tấm tơi xốp kèm nước mắm ngọt.', price: 50000, image: 'https://images.unsplash.com/photo-1490645935967-10de6ba17061?q=80&w=600&auto=format&fit=crop', badge: 'Tinh Túy Sài Thành' },
            { id: 'p6', name: 'Chả Giò Tôm Thịt (6 Cái)', category: 'snacks', desc: 'Vỏ giòn tan, nhân đậm đà, ăn kèm rau sống cực cuốn.', price: 45000, image: 'https://images.unsplash.com/photo-1544025162-d76694265947?q=80&w=600&auto=format&fit=crop', badge: 'Ăn Vặt' },
            { id: 'p7', name: 'Trà Sen Vàng Thượng Hạng', category: 'drinks', desc: 'Hương trà thanh thuần quyện cùng hạt sen bùi dẻo.', price: 29000, image: 'https://images.unsplash.com/photo-1576092768241-dec231879fc3?q=80&w=600&auto=format&fit=crop', badge: 'Giải Nhiệt' },
            { id: 'p8', name: 'Cà Phê Trứng Hà Nội', category: 'drinks', desc: 'Sự kết hợp tinh tế giữa cà phê phin và kem trứng béo ngậy.', price: 35000, image: 'https://images.unsplash.com/photo-1514432324607-a09d9b4aefdd?q=80&w=600&auto=format&fit=crop', badge: 'Di Sản Việt' }
        ];

        let cart = [];
        let currentFilter = 'all';
        let searchQuery = '';

        const productsGrid = document.getElementById('productsGrid');
        const cartDrawer = document.getElementById('cartDrawer');
        const cartOverlay = document.getElementById('cartOverlay');
        const cartPanel = document.getElementById('cartPanel');
        const closeCartBtn = document.getElementById('closeCartBtn');
        const cartBtn = document.getElementById('cartBtn');
        const cartCount = document.getElementById('cartCount');
        const cartItemsList = document.getElementById('cartItemsList');
        const cartTotalSum = document.getElementById('cartTotalSum');
        const checkoutModal = document.getElementById('checkoutModal');
        const checkoutPanel = document.getElementById('checkoutPanel');
        const checkoutSum = document.getElementById('checkoutSum');
        const toastContainer = document.getElementById('toastContainer');
        const globalSearch = document.getElementById('globalSearch');
        const mobileSearch = document.getElementById('mobileSearch');

        function renderProducts() {
            productsGrid.innerHTML = '';
            const filtered = products.filter(p => {
                const matchesCategory = (currentFilter === 'all' || p.category === currentFilter);
                const matchesSearch = p.name.toLowerCase().includes(searchQuery.toLowerCase()) || 
                                      p.desc.toLowerCase().includes(searchQuery.toLowerCase());
                return matchesCategory && matchesSearch;
            });

            if (filtered.length === 0) {
                productsGrid.innerHTML = `<div class="col-span-full py-16 text-center text-gray-500 font-bold">Không tìm thấy món ăn phù hợp!</div>`;
                return;
            }

            filtered.forEach(p => {
                const badgeHTML = p.badge ? `<span class="absolute top-4 left-4 bg-brandRed text-white text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider z-10 shadow-sm">${p.badge}</span>` : '';
                const card = document.createElement('div');
                card.className = "bg-white rounded-3xl overflow-hidden border border-brandGreen/5 hover:border-brandGreen/10 shadow-md hover:shadow-xl transition-all duration-300 flex flex-col group relative";
                card.innerHTML = `
                    ${badgeHTML}
                    <div class="h-60 overflow-hidden relative">
                        <img src="${p.image}" alt="${p.name}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                        <span class="absolute bottom-4 right-4 bg-white/95 backdrop-blur-sm text-brandGreen font-bold px-3 py-1.5 rounded-xl shadow-md text-sm">
                            ${p.price.toLocaleString('vi-VN')}đ
                        </span>
                    </div>
                    <div class="p-6 flex-grow flex flex-col justify-between space-y-4">
                        <div class="space-y-2">
                            <h3 class="font-title text-xl font-bold text-brandGreen group-hover:text-brandRed transition-colors">${p.name}</h3>
                            <p class="text-xs text-gray-500 line-clamp-2">${p.desc}</p>
                        </div>
                        <button onclick="addToCart('${p.id}')" class="w-full bg-brandCream text-brandGreen hover:bg-brandGreen hover:text-white font-bold py-2.5 px-4 rounded-xl transition-all duration-300 flex items-center justify-center gap-2 text-sm border border-brandGreen/10">
                            MUA NGAY
                        </button>
                    </div>
                `;
                productsGrid.appendChild(card);
            });
        }

        window.filterCategory = function(catId) {
            currentFilter = catId;
            document.querySelectorAll('.category-btn').forEach(btn => {
                btn.className = "category-btn px-6 py-3 rounded-full font-bold text-sm whitespace-nowrap transition-all duration-300 flex items-center gap-2 shadow-sm bg-white hover:bg-brandCream border border-brandGreen/10 text-brandDark";
            });
            const activeBtn = document.getElementById(`cat-${catId}`);
            if (activeBtn) activeBtn.className = "category-btn px-6 py-3 rounded-full font-bold text-sm whitespace-nowrap transition-all duration-300 flex items-center gap-2 shadow-sm bg-brandGreen text-white";
            renderProducts();
        }

        function showToast(message) {
            const toast = document.createElement('div');
            toast.className = "flex items-center gap-3 p-4 rounded-2xl shadow-xl border text-sm transition-all duration-300 transform bg-white border-brandGreen/20 text-brandGreen font-semibold";
            toast.innerHTML = `<i class="fa-solid fa-circle-check text-lg text-brandGreen"></i><div>${message}</div>`;
            toastContainer.appendChild(toast);
            setTimeout(() => toast.remove(), 3000);
        }

        window.addToCart = function(prodId) {
            const product = products.find(p => p.id === prodId);
            const existItem = cart.find(item => item.id === prodId);
            if (existItem) existItem.quantity += 1;
            else cart.push({ ...product, quantity: 1 });
            updateCartUI();
            showToast(`Đã thêm ${product.name} vào giỏ hàng!`);
        }

        window.changeQty = function(prodId, amt) {
            const item = cart.find(i => i.id === prodId);
            if (!item) return;
            item.quantity += amt;
            if (item.quantity <= 0) cart = cart.filter(i => i.id !== prodId);
            updateCartUI();
        }

        window.removeFromCart = function(prodId) {
            cart = cart.filter(i => i.id !== prodId);
            updateCartUI();
        }

        window.clearCart = function() {
            cart = [];
            updateCartUI();
        }

        function updateCartUI() {
            const count = cart.reduce((acc, item) => acc + item.quantity, 0);
            cartCount.textContent = count;
            cartItemsList.innerHTML = '';
            let total = 0;

            if (cart.length === 0) {
                cartItemsList.innerHTML = `<div class="py-16 text-center text-gray-400 text-sm font-bold">Giỏ hàng đang trống!</div>`;
            } else {
                cart.forEach(item => {
                    total += item.price * item.quantity;
                    const el = document.createElement('div');
                    el.className = "flex gap-3 bg-brandCream/40 border border-brandGreen/5 p-3 rounded-2xl relative";
                    el.innerHTML = `
                        <img src="${item.image}" class="w-16 h-16 object-cover rounded-xl shrink-0">
                        <div class="flex-grow space-y-1">
                            <h4 class="font-bold text-sm text-brandGreen">${item.name}</h4>
                            <p class="text-xs text-brandRed font-bold">${item.price.toLocaleString('vi-VN')}đ</p>
                            <div class="flex items-center gap-2 mt-1">
                                <button onclick="changeQty('${item.id}', -1)" class="w-5 h-5 rounded-full bg-white border flex items-center justify-center text-xs">-</button>
                                <span class="text-xs font-bold w-4 text-center">${item.quantity}</span>
                                <button onclick="changeQty('${item.id}', 1)" class="w-5 h-5 rounded-full bg-white border flex items-center justify-center text-xs">+</button>
                            </div>
                        </div>
                        <button onclick="removeFromCart('${item.id}')" class="absolute top-2 right-2 text-gray-400 hover:text-brandRed"><i class="fa-solid fa-trash-can text-xs"></i></button>
                    `;
                    cartItemsList.appendChild(el);
                });
            }
            cartTotalSum.textContent = total.toLocaleString('vi-VN') + 'đ';
        }

        function toggleCart(isOpen) {
            if (isOpen) {
                cartDrawer.classList.remove('hidden');
                setTimeout(() => {
                    cartOverlay.classList.replace('opacity-0', 'opacity-100');
                    cartPanel.classList.replace('translate-x-full', 'translate-x-0');
                }, 10);
            } else {
                cartOverlay.classList.replace('opacity-100', 'opacity-0');
                cartPanel.classList.replace('translate-x-0', 'translate-x-full');
                setTimeout(() => cartDrawer.classList.add('hidden'), 500);
            }
        }

        cartBtn.addEventListener('click', () => toggleCart(true));
        closeCartBtn.addEventListener('click', () => toggleCart(false));
        cartOverlay.addEventListener('click', () => toggleCart(false));

        window.openCheckoutModal = function() {
            if (cart.length === 0) return;
            toggleCart(false);
            const total = cart.reduce((acc, item) => acc + (item.price * item.quantity), 0);
            checkoutSum.textContent = total.toLocaleString('vi-VN') + 'đ';
            checkoutModal.classList.remove('hidden');
        }

        window.closeCheckoutModal = function() {
            checkoutModal.classList.add('hidden');
        }

        window.togglePaymentSelection = function() {
            const method = document.querySelector('input[name="paymentMethod"]:checked').value;
            document.getElementById('bankQRSection').classList.toggle('hidden', method === 'BANK');
        }

        // HÀM XỬ LÝ KHI ẤN ĐẶT HÀNG -> RA MÃ QR CHÍNH XÁC SỐ TIỀN VÀ NỘI DUNG
        window.submitOrder = function(event) {
            event.preventDefault();
            
            const totalAmount = cart.reduce((acc, item) => acc + (item.price * item.quantity), 0);
            const orderId = 'HVV' + Math.floor(100000 + Math.random() * 900000);
            const method = document.querySelector('input[name="paymentMethod"]:checked').value;

            // Đổ dữ liệu thông tin khách ra modal thành công
            document.getElementById('successName').textContent = document.getElementById('custName').value;
            document.getElementById('successPhone').textContent = document.getElementById('custPhone').value;
            document.getElementById('successAddress').textContent = document.getElementById('custAddress').value;
            document.getElementById('orderIdTag').textContent = orderId;
            document.getElementById('successTotal').textContent = totalAmount.toLocaleString('vi-VN') + 'đ';
            
            const qrContainer = document.getElementById('dynamicQRContainer');
            const subMessage = document.getElementById('successSubMessage');

            if (method === 'BANK') {
                 
                const bankID = 'TCB'; 
                const accountNo = '19076554744017';
                const accountName = 'HUONG VI VIET CO';
                const template = 'qr_only'; // Bản QR rút gọn sạch đẹp
                
                const vietQRUrl = `https://img.vietqr.io/image/${bankID}-${accountNo}-${template}.png?amount=${totalAmount}&addInfo=THANH%20TOAN%20${orderId}&accountName=${encodeURIComponent(accountName)}`;
                
                // Hiển thị ảnh QR và đổi thông báo
                document.getElementById('dynamicQRImg').src = vietQRUrl;
                qrContainer.classList.remove('hidden');
                subMessage.textContent = "Đơn hàng đã được ghi nhận. Vui lòng quét mã QR dưới đây để hoàn tất thanh toán.";
            } else {
                // Nếu chọn COD thì ẩn vùng QR đi
                qrContainer.classList.add('hidden');
                subMessage.textContent = "Cảm ơn bạn đã đặt hàng! Anh shipper đang chuẩn bị giao món ăn nóng hổi đến cho bạn, vui lòng chuẩn bị tiền mặt khi nhận hàng nhé.";
            }
            
            // Xoá giỏ hàng và chuyển modal
            cart = [];
            updateCartUI();
            closeCheckoutModal();
            document.getElementById('successModal').classList.remove('hidden');
            document.getElementById('checkoutForm').reset();
        }

        window.closeSuccessModal = function() {
            document.getElementById('successModal').classList.add('hidden');
        }

        globalSearch.addEventListener('input', (e) => { searchQuery = e.target.value; renderProducts(); });
        mobileSearch.addEventListener('input', (e) => { searchQuery = e.target.value; renderProducts(); });

        window.onload = function() { renderProducts(); updateCartUI(); }
    </script>
</body>
</html>
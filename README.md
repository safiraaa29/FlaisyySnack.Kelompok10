# FlaisyySnack.Kelompok10
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flaisy Snack - Pedas Nikmat yang bikin ketagihan!</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter (main), Chewy (fun/title) -->
    <link href="https://fonts.googleapis.com/css2?family=Chewy&family=Inter:wght@100..900&display=swap" rel="stylesheet">
    <!-- Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
    
    <!-- Firebase Imports -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, addDoc, onSnapshot, collection, query, serverTimestamp, setLogLevel } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // Firebase Configuration and Initialization
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

        if (Object.keys(firebaseConfig).length > 0) {
            setLogLevel('debug'); // Enable Firestore logging
            window.app = initializeApp(firebaseConfig);
            window.db = getFirestore(window.app);
            window.auth = getAuth(window.app);
        } else {
            console.error("Firebase config is missing. Database features will be disabled.");
        }

        // Global state for user and auth readiness
        window.authState = {
            userId: null,
            isAuthReady: false
        };

        // 1. Authentication
        async function initAuthAndFirestore() {
            if (!window.auth) return;

            // Sign in process
            try {
                if (initialAuthToken) {
                    await signInWithCustomToken(window.auth, initialAuthToken);
                } else {
                    await signInAnonymously(window.auth);
                }
            } catch (error) {
                console.error("Firebase authentication failed:", error);
            }

            // Auth state listener
            onAuthStateChanged(window.auth, (user) => {
                if (user) {
                    window.authState.userId = user.uid;
                } else {
                    window.authState.userId = crypto.randomUUID(); // Fallback ID
                }
                window.authState.isAuthReady = true;
                console.log("Auth State Ready. User ID:", window.authState.userId);
                
                // Immediately start listening for comments once authenticated
                if (window.authState.isAuthReady) {
                    setupCommentsListener();
                }
            });
        }
        
        // 2. Comments Listener Setup
        function setupCommentsListener() {
            if (!window.db) return;
            const commentsContainer = document.getElementById('comments-list');
            const path = /artifacts/${appId}/public/data/flaisy_snack_comments;
            
            const commentsQuery = query(collection(window.db, path));
            
            onSnapshot(commentsQuery, (snapshot) => {
                const comments = [];
                snapshot.forEach(doc => {
                    comments.push({ id: doc.id, ...doc.data() });
                });
                
                // Sort by timestamp descending (newest first)
                comments.sort((a, b) => (b.timestamp?.seconds || 0) - (a.timestamp?.seconds || 0));

                renderComments(comments);
            }, (error) => {
                console.error("Error fetching comments:", error);
                commentsContainer.innerHTML = <p class="text-red-500">Gagal memuat komentar: ${error.message}</p>;
            });
        }

        // 3. Render Comments
        function renderComments(comments) {
            const commentsContainer = document.getElementById('comments-list');
            commentsContainer.innerHTML = '';

            if (comments.length === 0) {
                commentsContainer.innerHTML = '<p class="text-center text-gray-500 italic p-4">Belum ada komentar. Jadilah yang pertama!</p>';
                return;
            }

            comments.forEach(comment => {
                const date = comment.timestamp ? new Date(comment.timestamp.seconds * 1000).toLocaleDateString('id-ID') : 'Tanggal tidak diketahui';
                
                const commentElement = document.createElement('div');
                commentElement.className = 'bg-white p-4 rounded-xl shadow-lg border border-gray-100 hover:shadow-xl transition duration-300';
                commentElement.innerHTML = `
                    <p class="font-semibold text-lg text-terracotta">${comment.name || 'Anonim'}</p>
                    <p class="text-sm text-gray-400 mb-2">${date}</p>
                    <p class="text-gray-700 leading-relaxed">${comment.comment}</p>
                `;
                commentsContainer.appendChild(commentElement);
            });
        }

        // 4. Submit Comment Function (Global access for the form)
        window.submitComment = async (event) => {
            event.preventDefault();

            if (!window.db || !window.authState.isAuthReady) {
                document.getElementById('comment-status').textContent = 'Sistem database belum siap. Mohon tunggu sebentar.';
                return;
            }

            const nameInput = document.getElementById('comment-name');
            const commentInput = document.getElementById('comment-text');
            const name = nameInput.value.trim() || 'Anonim';
            const comment = commentInput.value.trim();
            const statusDiv = document.getElementById('comment-status');

            if (!comment) {
                statusDiv.textContent = 'Komentar tidak boleh kosong!';
                statusDiv.classList.add('text-red-500');
                return;
            }

            statusDiv.textContent = 'Mengirim komentar...';
            statusDiv.classList.remove('text-red-500', 'text-green-500');
            statusDiv.classList.add('text-orange-500');

            try {
                const path = /artifacts/${appId}/public/data/flaisy_snack_comments;
                await addDoc(collection(window.db, path), {
                    name: name,
                    comment: comment,
                    userId: window.authState.userId,
                    timestamp: serverTimestamp()
                });

                nameInput.value = '';
                commentInput.value = '';
                statusDiv.textContent = 'Komentar berhasil ditambahkan!';
                statusDiv.classList.remove('text-orange-500');
                statusDiv.classList.add('text-green-500');

            } catch (error) {
                console.error("Error submitting comment:", error);
                statusDiv.textContent = Gagal mengirim komentar: ${error.message};
                statusDiv.classList.remove('text-orange-500', 'text-green-500');
                statusDiv.classList.add('text-red-500');
            }
        };

        // Start the process
        initAuthAndFirestore();
    </script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'soft-cream': '#F8F4E3',
                        'terracotta': '#E06B5B',
                        'spicy-red': '#D32F2F',
                        'dark-text': '#333333',
                    },
                    fontFamily: {
                        'title': ['Chewy', 'cursive'],
                        'body': ['Inter', 'sans-serif'],
                        'bubble': ['Chewy', 'cursive'], // Reusing Chewy for the 'Joypops/bubble pop' feel
                    },
                    keyframes: {
                        chiliFall: {
                            '0%': { transform: 'translateY(-10px) translateX(0) rotate(0deg)', opacity: 1 },
                            '100%': { transform: 'translateY(100vh) translateX(50px) rotate(360deg)', opacity: 0.5 },
                        },
                        pop: {
                            '0%, 100%': { transform: 'scale(1)' },
                            '50%': { transform: 'scale(1.05)' },
                        }
                    },
                    animation: {
                        chiliFall: 'chiliFall 8s linear infinite',
                        pop: 'pop 0.5s ease-in-out',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #F8F4E3; /* soft-cream */
            color: #333333; /* dark-text */
            overflow-x: hidden;
        }
        .chili-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            overflow: hidden;
            z-index: -1;
        }
        .chili {
            position: absolute;
            font-size: 20px;
            color: #D32F2F; /* spicy-red */
            opacity: 0;
            animation: chiliFall 8s linear infinite;
        }
        .text-bubble {
            font-family: 'Chewy', cursive;
        }
        .btn-primary {
            @apply bg-terracotta text-white font-bold py-3 px-6 rounded-full shadow-lg transition duration-300 hover:bg-spicy-red hover:shadow-xl transform hover:scale-105;
        }
        .product-card {
            @apply bg-white p-6 rounded-2xl shadow-xl border-t-4 border-terracotta transform hover:scale-[1.02] transition duration-300;
        }
        .payment-logo {
            @apply h-10 w-auto object-contain transition duration-300 hover:scale-110 grayscale hover:grayscale-0;
        }
        .modal-overlay {
            background-color: rgba(0, 0, 0, 0.7);
        }
        .text-terracotta {
            color: #E06B5B;
        }
    </style>
</head>
<body class="font-body antialiased">

    <!-- Animasi Cabai Jatuh Background -->
    <div id="chili-bg" class="chili-bg"></div>

    <!-- Modal for Order Confirmation -->
    <div id="order-modal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 modal-overlay">
        <div class="bg-white rounded-3xl p-8 w-full max-w-lg shadow-2xl transform transition-all duration-300 scale-100">
            <h2 class="text-3xl text-bubble text-spicy-red mb-4 border-b-2 border-terracotta pb-2">Konfirmasi Pesanan Anda</h2>
            <div id="modal-content" class="space-y-3 text-gray-700">
                <!-- Rincian Pesanan Akan Dimasukkan di sini oleh JS -->
            </div>
            <p class="mt-4 text-lg font-bold">Total Pembayaran: <span id="modal-total-price" class="text-terracotta">Rp 0</span></p>
            
            <div class="mt-6 space-y-4">
                <label for="customer-name" class="block text-sm font-medium text-dark-text">Nama Lengkap:</label>
                <input type="text" id="customer-name" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-terracotta focus:border-terracotta transition" placeholder="Cth: Safira Dwi Natasya" required>

                <label for="customer-address" class="block text-sm font-medium text-dark-text">Alamat Lengkap (Termasuk Kode Pos/Patokan):</label>
                <textarea id="customer-address" rows="3" class="w-full p-3 border border-gray-300 rounded-lg focus:ring-terracotta focus:border-terracotta transition" placeholder="Cth: Jl. Kenanga No. 12, RT 01/RW 02, Kec. Matraman, Jakarta Timur" required></textarea>

                <label class="block text-sm font-medium text-dark-text">Metode Pembayaran:</label>
                <div id="payment-options" class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                    <button data-method="DANA" class="payment-btn bg-blue-500 text-white p-2 rounded-lg text-sm transition hover:bg-blue-600">DANA</button>
                    <button data-method="GoPay" class="payment-btn bg-green-500 text-white p-2 rounded-lg text-sm transition hover:bg-green-600">GoPay</button>
                    <button data-method="OVO" class="payment-btn bg-purple-500 text-white p-2 rounded-lg text-sm transition hover:bg-purple-600">OVO</button>
                    <button data-method="ShopeePay" class="payment-btn bg-orange-500 text-white p-2 rounded-lg text-sm transition hover:bg-orange-600">ShopeePay</button>
                    <button data-method="QRIS" class="payment-btn bg-sky-500 text-white p-2 rounded-lg text-sm transition hover:bg-sky-600">QRIS</button>
                    <button data-method="COD" class="payment-btn bg-gray-500 text-white p-2 rounded-lg text-sm transition hover:bg-gray-600">Bayar di Tempat (COD)</button>
                </div>
                <p id="selected-payment" class="text-sm font-medium text-terracotta mt-2"></p>
            </div>
            
            <div id="status-message" class="mt-4 text-center text-red-500 font-medium"></div>

            <div class="flex justify-between mt-6">
                <button onclick="document.getElementById('order-modal').classList.add('hidden')" class="bg-gray-300 text-dark-text font-bold py-2 px-4 rounded-full transition hover:bg-gray-400">Batal</button>
                <button id="send-wa-btn" class="btn-primary flex items-center">
                    <i class="fab fa-whatsapp mr-2"></i> Kirim Pesanan ke Admin
                </button>
            </div>
        </div>
    </div>


    <!-- Header / Navbar -->
    <header class="bg-white shadow-md sticky top-0 z-40">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex justify-between items-center">
            <h1 class="text-3xl font-title text-terracotta">Flaisy Snack</h1>
            <button onclick="showCart()" class="relative text-dark-text p-2 rounded-full bg-soft-cream hover:bg-terracotta hover:text-white transition duration-300">
                <i class="fas fa-shopping-basket text-xl"></i>
                <span id="cart-count" class="absolute top-0 right-0 inline-flex items-center justify-center px-2 py-1 text-xs font-bold leading-none text-white transform translate-x-1/2 -translate-y-1/2 bg-spicy-red rounded-full">0</span>
            </button>
        </div>
    </header>

    <!-- Main Content -->
    <main class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pb-16">
        
        <!-- Hero Section -->
        <section class="text-center py-16 bg-soft-cream rounded-3xl my-8 shadow-inner border border-terracotta/30">
            <p class="text-xl font-bubble text-spicy-red animate-pop">Cemilan renyah, pedas bikin nangih!</p>
            <h2 class="text-6xl sm:text-7xl lg:text-8xl font-title text-terracotta leading-tight mt-2 mb-6">
                Pedas Nikmat<br class="sm:hidden"/> yang bikin<br/>ketagihan!
            </h2>
            <p class="text-lg max-w-2xl mx-auto text-dark-text mb-8">
                Rasakan sensasi kriuk dan bumbu pedas rahasia Flaisy Snack. Siap jadi teman setia di setiap momen santai Anda!
            </p>
            <button onclick="document.getElementById('products-section').scrollIntoView({ behavior: 'smooth' })" class="btn-primary">
                <i class="fas fa-hotdog mr-2"></i> Lihat Menu Pedas Kami!
            </button>
        </section>

        <!-- Product Section -->
        <section id="products-section" class="py-12">
            <h3 class="text-4xl font-title text-dark-text mb-10 text-center">Pilih Pedas Favoritmu!</h3>
            
            <div class="grid md:grid-cols-2 gap-8" id="product-list">
                <!-- Basreng Card -->
                <div class="product-card">
                    <img src="https://o-cdf.oramiland.com/unsafe/cnc-magazine.oramiland.com/parenting/original_images/Screen_Shot_2024-05-24_at_18.47.39.png" onerror="this.onerror=null;this.src='https://placehold.co/600x400/E06B5B/ffffff?text=Basreng+Pedas+Flaisy';" alt="Basreng Pedas Flaisy Snack" class="w-full h-48 object-cover rounded-xl mb-4 shadow-md">
                    <h4 class="text-3xl font-title text-terracotta">Basreng Pedas Kriuk!</h4>
                    <p class="text-sm font-semibold text-spicy-red mb-3">#BestSeller</p>
                    <p class="text-lg text-dark-text mb-4">Baso goreng renyah yang dibalut bumbu pedas spesial, gurih, dan bikin lidah bergoyang! Wajib coba!</p>
                    <div class="flex justify-between items-center">
                        <span class="text-2xl font-bold text-spicy-red">Rp 5.000 / pack</span>
                        <button onclick="addToCart('Basreng Pedas', 5000)" class="btn-primary text-sm px-4 py-2">
                            <i class="fas fa-plus mr-1"></i> Tambah
                        </button>
                    </div>
                </div>

                <!-- Makaroni Card -->
                <div class="product-card">
                    <img src="https://down-id.img.susercontent.com/file/85682004a253e70891e328dd4e103c46" onerror="this.onerror=null;this.src='https://placehold.co/600x400/F8F4E3/E06B5B?text=Makaroni+Pedas+Flaisy';" alt="Makaroni Pedas Flaisy Snack" class="w-full h-48 object-cover rounded-xl mb-4 shadow-md">
                    <h4 class="text-3xl font-title text-terracotta">Makaroni Pedas Level Up!</h4>
                    <p class="text-sm font-semibold text-spicy-red mb-3">#NagihBanget</p>
                    <p class="text-lg text-dark-text mb-4">Makaroni bantat dengan tekstur kriuk yang unik, bumbu pedas manis, siap menemani maraton film Anda!</p>
                    <div class="flex justify-between items-center">
                        <span class="text-2xl font-bold text-spicy-red">Rp 5.000 / pack</span>
                        <button onclick="addToCart('Makaroni Pedas', 5000)" class="btn-primary text-sm px-4 py-2">
                            <i class="fas fa-plus mr-1"></i> Tambah
                        </button>
                    </div>
                </div>
            </div>
            
            <!-- Cart Summary (Fixed at bottom for mobile) -->
            <div id="cart-summary-fixed" class="fixed bottom-0 left-0 right-0 bg-white p-4 shadow-2xl border-t-4 border-terracotta z-30 md:hidden flex justify-between items-center">
                <p class="text-xl font-bold text-dark-text">Total: <span id="cart-total-fixed" class="text-terracotta">Rp 0</span></p>
                <button onclick="showCart()" class="btn-primary py-2 px-4 flex items-center">
                    <i class="fas fa-shopping-basket mr-2"></i> Checkout (<span id="cart-count-fixed">0</span>)
                </button>
            </div>
        </section>
        
        <!-- Payment Method Section -->
        <section class="py-12">
            <h3 class="text-4xl font-title text-dark-text mb-8 text-center">Pilihan Pembayaran Mudah</h3>
            <p class="text-center text-lg max-w-xl mx-auto mb-8">Pilih metode pembayaran favoritmu, cepat, dan aman!</p>
            <div class="bg-white p-8 rounded-2xl shadow-xl">
                <div class="flex flex-wrap justify-center items-center gap-6 sm:gap-10">
                    <img src="https://placehold.co/100x40/003C7A/ffffff?text=DANA" alt="Logo DANA" class="payment-logo" />
                    <img src="https://placehold.co/100x40/00AA4D/ffffff?text=GoPay" alt="Logo GoPay" class="payment-logo" />
                    <img src="https://placehold.co/100x40/4C2F92/ffffff?text=OVO" alt="Logo OVO" class="payment-logo" />

# LaporPJU.github.io
MERUPAKAN APLIKASI LAPOR PJU
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lapormu - Pengaduan Lampu Jalan Padam</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <style>
        .gradient-bg {
            background: linear-gradient(135deg, #1e3a8a 0%, #3b82f6 100%);
        }
        #map {
            height: 200px;
            border-radius: 0.5rem;
            z-index: 1;
        }
    </style>
</head>
<body class="bg-gray-50 font-sans min-h-screen">

    <div id="authContainer" class="min-h-screen flex items-center justify-center px-4 py-12 hidden">
        <div class="max-w-md w-full bg-white p-8 rounded-2xl shadow-md border border-gray-100">
            <div class="text-center mb-8">
                <h2 class="text-3xl font-bold text-gray-800">💡 LAPOR-PJU</h2>
                <p id="authSubtitle" class="text-gray-500 mt-2">Silakan masuk untuk membuat pengaduan</p>
                <div class="mt-2 bg-amber-50 text-amber-800 text-xs p-2 rounded-lg border border-amber-200">
                    <strong>💡 Info Simulasi Petugas:</strong> masukkan <strong>dinhub demak</strong> untuk masuk sebagai Admin/Tindak Lanjut.
                </div>
            </div>

            <form id="formAuth" class="space-y-4">
                <div id="groupNama" class="hidden">
                    <label class="block text-sm font-medium text-gray-700 mb-1">Nama Lengkap</label>
                    <input type="text" id="authNama" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
                </div>

                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Nomor HP / WhatsApp</label>
                    <input type="tel" id="authKontak" required placeholder="Contoh: 08123456789 atau dinhub demak(petugas)" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
                </div>

                <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">Password</label>
                    <input type="password" id="authPassword" required placeholder="••••••••" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500">
                </div>

                <button type="submit" id="btnAuthSubmit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2.5 px-4 rounded-lg transition duration-200 shadow-md">
                    Masuk
                </button>
            </form>

            <div class="text-center mt-6 text-sm text-gray-600">
                <span id="toggleText">Belan punya akun?</span>
                <button id="btnToggleAuth" class="text-blue-600 font-semibold hover:underline focus:outline-none ml-1">Daftar Sekarang</button>
            </div>
        </div>
    </div>

    <div id="appContainer" class="hidden">
        <header class="gradient-bg text-white shadow-md">
            <div class="container mx-auto px-4 py-6 flex justify-between items-center">
                <div>
                    <h1 class="text-2xl font-bold tracking-wide">💡 LAPOR-PJU</h1>
                    <p class="text-sm opacity-90 hidden sm:block">Layanan Aduan Lampu Penerangan Jalan Umum</p>
                </div>
                <div class="flex items-center space-x-4">
                    <span id="userDisplay" class="text-sm font-medium bg-blue-700 px-3 py-1.5 rounded-lg border border-blue-400">Halo, User</span>
                    <button id="btnLogout" class="bg-red-500 hover:bg-red-600 text-white text-xs font-semibold px-3 py-1.5 rounded-lg transition shadow-xs">
                        Logout
                    </button>
                </div>
            </div>
        </header>

        <main class="container mx-auto px-4 py-8 max-w-6xl">
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                
                <div class="lg:col-span-1">
                    <div id="panelWarga" class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100 sticky top-6">
                        <h2 class="text-xl font-bold text-gray-800 mb-4 border-b pb-2">Buat Laporan Baru</h2>
                        
                        <form id="formAduan" class="space-y-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-400 mb-1">Nama Pelapor (Otomatis)</label>
                                <input type="text" id="nama" readonly class="w-full px-3 py-2 border border-gray-200 bg-gray-100 text-gray-500 rounded-lg cursor-not-allowed">
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-gray-400 mb-1">Nomor HP/WhatsApp (Otomatis)</label>
                                <input type="tel" id="kontak" readonly class="w-full px-3 py-2 border border-gray-200 bg-gray-100 text-gray-500 rounded-lg cursor-not-allowed">
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-1">Lokasi/Alamat Lampu Padam</label>
                                <textarea id="lokasi" required rows="2" placeholder="Nama jalan, RT/RW, patokan lokasi..." 
                                    class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-1">Titik Koordinat Lokasi (Klik pada Peta)</label>
                                <input type="text" id="koordinat" readonly required placeholder="Klik peta di bawah..." class="w-full px-3 py-2 border border-gray-300 bg-gray-50 text-gray-600 rounded-lg text-sm mb-2 focus:outline-none">
                                <div id="map"></div>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-1">Foto Bukti Kerusakan</label>
                                <input type="file" id="fotoBukti" accept="image/*" required class="w-full text-sm text-gray-500 file:mr-4 file:py-2 file:px-4 file:rounded-lg file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100">
                                <div id="fotoPreviewContainer" class="mt-2 hidden">
                                    <img id="fotoPreview" class="w-full h-32 object-cover rounded-lg border border-gray-200" src="" alt="Pratinjau Foto">
                                </div>
                            </div>

                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-1">Keterangan Tambahan</label>
                                <textarea id="keterangan" rows="2" placeholder="Contoh: Lampu berkedip lalu mati, sudah 3 hari..." 
                                    class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"></textarea>
                            </div>

                            <button type="submit" 
                                class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2.5 px-4 rounded-lg transition duration-200 shadow-md">
                                Kirim Laporan
                            </button>
                        </form>
                    </div>

                    <div id="panelPetugas" class="bg-slate-800 text-white p-6 rounded-2xl shadow-sm hidden sticky top-6">
                        <div class="flex items-center space-x-2 text-amber-400 mb-2">
                            <span>🛡️</span>
                            <span class="text-xs font-bold tracking-wider uppercase">Mode Administrator</span>
                        </div>
                        <h2 class="text-xl font-bold mb-3">Menu Petugas Lapangan</h2>
                        <p class="text-sm text-slate-300 leading-relaxed mb-4">
                            Anda masuk sebagai manajemen posko. Silakan pilih tombol <span class="bg-blue-600 px-1.5 py-0.5 rounded text-xs font-semibold">Tindak Lanjut</span> pada daftar aduan masuk di sebelah kanan untuk memperbarui progres perbaikan.
                        </p>
                    </div>
                </div>

                <div class="lg:col-span-2">
                    <div class="bg-white p-6 rounded-2xl shadow-sm border border-gray-100">
                        <div class="flex justify-between items-center mb-4 border-b pb-2">
                            <h2 class="text-xl font-bold text-gray-800">Daftar Aduan Masyarakat</h2>
                            <span id="totalAduan" class="bg-blue-100 text-blue-800 text-xs font-semibold px-2.5 py-1 rounded-full">0 Laporan</span>
                        </div>

                        <div id="daftarAduan" class="space-y-4 max-h-[700px] overflow-y-auto pr-2">
                            <p id="pesanKosong" class="text-center text-gray-500 py-8">Belum ada aduan masuk. Jadilah yang pertama melapor!</p>
                        </div>
                    </div>
                </div>

            </div>
        </main>

        <footer class="bg-gray-800 text-gray-400 text-center py-6 mt-12 border-t border-gray-700">
            <p class="text-sm">&copy; 2026 Aplikasi Layanan Masyarakat. All Rights Reserved.</p>
        </footer>
    </div>


    <script>
        // DOM Elemen Kontainer Utama
        const authContainer = document.getElementById('authContainer');
        const appContainer = document.getElementById('appContainer');

        // DOM Elemen Autentikasi
        const formAuth = document.getElementById('formAuth');
        const groupNama = document.getElementById('groupNama');
        const authNama = document.getElementById('authNama');
        const authKontak = document.getElementById('authKontak');
        const authPassword = document.getElementById('authPassword');
        const btnAuthSubmit = document.getElementById('btnAuthSubmit');
        const btnToggleAuth = document.getElementById('btnToggleAuth');
        const toggleText = document.getElementById('toggleText');
        const authSubtitle = document.getElementById('authSubtitle');
        const userDisplay = document.getElementById('userDisplay');
        const btnLogout = document.getElementById('btnLogout');

        // DOM Elemen Aplikasi Utama
        const formAduan = document.getElementById('formAduan');
        const daftarAduan = document.getElementById('daftarAduan');
        const pesanKosong = document.getElementById('pesanKosong');
        const totalAduanBadge = document.getElementById('totalAduan');
        const panelWarga = document.getElementById('panelWarga');
        const panelPetugas = document.getElementById('panelPetugas');
        
        // Element Baru Foto & Maps
        const fotoBuktiInput = document.getElementById('fotoBukti');
        const fotoPreviewContainer = document.getElementById('fotoPreviewContainer');
        const fotoPreview = document.getElementById('fotoPreview');
        const koordinatInput = document.getElementById('koordinat');

        let isLoginMode = true;
        let map, marker;
        let fotoBase64 = ""; // Menampung data string foto

        // Inisialisasi Database LocalStorage
        let databaseUser = JSON.parse(localStorage.getItem('pju_users')) || [];
        let databaseAduan = JSON.parse(localStorage.getItem('pju_aduan')) || [];
        let currentUser = JSON.parse(sessionStorage.getItem('pju_current_user')) || null;

        // --- SISTEM PETA LEAFLET ---
        function initMap() {
            if (map) return; // Cegah inisialisasi ganda
            
            // default koordinat (contoh: Alun-alun Demak/Semarang atau tengah Indonesia)
            const defaultLat = -6.8912;
            const defaultLng = 110.6397;

            map = L.map('map').setView([defaultLat, defaultLng], 13);
            L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                attribution: '&copy; OpenStreetMap contributors'
            }).addTo(map);

            // Event saat peta diklik
            map.on('click', function(e) {
                const lat = e.latlng.lat.toFixed(6);
                const lng = e.latlng.lng.toFixed(6);
                koordinatInput.value = `${lat}, ${lng}`;

                if (marker) {
                    marker.setLatLng(e.latlng);
                } else {
                    marker = L.marker(e.latlng).addTo(map);
                }
            });
        }

        // --- HANDLER PREVIEW FOTO ---
        fotoBuktiInput.addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(event) {
                    fotoBase64 = event.target.result;
                    fotoPreview.src = fotoBase64;
                    fotoPreviewContainer.classList.remove('hidden');
                };
                reader.readAsDataURL(file);
            }
        });

        // --- FUNGSI PROTEKSI HALAMAN & SESSION ---
        function checkSession() {
            if (currentUser) {
                authContainer.classList.add('hidden');
                appContainer.classList.remove('hidden');
                
                if (currentUser.role === 'petugas') {
                    userDisplay.textContent = `👷 ${currentUser.nama} (Petugas)`;
                    panelWarga.classList.add('hidden');
                    panelPetugas.classList.remove('hidden');
                } else {
                    userDisplay.textContent = `👤 ${currentUser.nama}`;
                    panelWarga.classList.remove('hidden');
                    panelPetugas.classList.add('hidden');
                    
                    document.getElementById('nama').value = currentUser.nama;
                    document.getElementById('kontak').value = currentUser.kontak;
                    
                    // Render peta hanya ketika panel warga aktif dibuka
                    setTimeout(initMap, 300);
                }
                renderAduan();
            } else {
                appContainer.classList.add('hidden');
                authContainer.classList.remove('hidden');
                switchAuthMode(true);
            }
        }

        function switchAuthMode(toLogin) {
            isLoginMode = toLogin;
            formAuth.reset();
            if (isLoginMode) {
                groupNama.classList.add('hidden');
                authNama.removeAttribute('required');
                authSubtitle.textContent = "Silakan masuk untuk membuat pengaduan";
                btnAuthSubmit.textContent = "Masuk";
                toggleText.textContent = "Belum punya akun?";
                btnToggleAuth.textContent = "Daftar Sekarang";
            } else {
                groupNama.classList.remove('hidden');
                authNama.setAttribute('required', 'required');
                authSubtitle.textContent = "Lengkapi data untuk mendaftar akun baru";
                btnAuthSubmit.textContent = "Daftar Akun";
                toggleText.textContent = "Sudah punya akun?";
                btnToggleAuth.textContent = "Masuk di sini";
            }
        }

        btnToggleAuth.addEventListener('click', () => switchAuthMode(!isLoginMode));

        formAuth.addEventListener('submit', function(e) {
            e.preventDefault();
            const kontak = authKontak.value.trim();
            const password = authPassword.value;

            if (isLoginMode) {
                if (kontak === "dinhub demak") {
                    currentUser = { id: 999, nama: "Admin Internal", kontak: "dinhub demak", role: "petugas" };
                    sessionStorage.setItem('pju_current_user', JSON.stringify(currentUser));
                    alert('Anda masuk sebagai PETUGAS OPERASIONAL LAPANGAN PJU.');
                    checkSession();
                    return;
                }

                const user = databaseUser.find(u => u.kontak === kontak && u.password === password);
                if (user) {
                    currentUser = { ...user, role: "warga" };
                    sessionStorage.setItem('pju_current_user', JSON.stringify(currentUser));
                    alert(`Selamat datang kembali, ${user.nama}!`);
                    checkSession();
                } else {
                    alert('Nomor HP atau password salah. Silakan coba lagi.');
                }
            } else {
                const nama = authNama.value.trim();
                if (kontak === "dinhub demak") {
                    alert('Nomor ini diproteksi khusus untuk akun internal petugas!');
                    return;
                }
                const isExist = databaseUser.some(u => u.kontak === kontak);
                if (isExist) {
                    alert('Nomor HP ini sudah terdaftar. Silakan langsung login.');
                    switchAuthMode(true);
                    return;
                }

                const userBaru = { id: Date.now(), nama, kontak, password };
                databaseUser.push(userBaru);
                localStorage.setItem('pju_users', JSON.stringify(databaseUser));
                alert('Pendaftaran berhasil! Silakan login menggunakan akun Anda.');
                switchAuthMode(true);
            }
        });

        btnLogout.addEventListener('click', () => {
            if (confirm('Apakah Anda yakin ingin keluar?')) {
                sessionStorage.removeItem('pju_current_user');
                currentUser = null;
                checkSession();
            }
        });

        // --- RENDER DAFTAR ADUAN ---
        function renderAduan() {
            daftarAduan.innerHTML = '';
            if (databaseAduan.length === 0) {
                daftarAduan.appendChild(pesanKosong);
                totalAduanBadge.textContent = "0 Laporan";
                return;
            }

            totalAduanBadge.textContent = `${databaseAduan.length} Laporan`;

            [...databaseAduan].reverse().forEach((aduan) => {
                const card = document.createElement('div');
                card.className = "p-5 border border-gray-100 bg-gray-50 rounded-xl space-y-3 shadow-xs relative";
                
                let statusClass = "bg-yellow-100 text-yellow-800";
                if(aduan.status === "Diproses") statusClass = "bg-blue-100 text-blue-800";
                if(aduan.status === "Selesai") statusClass = "bg-green-100 text-green-800";

                let aksiPetugasHTML = '';
                if (currentUser && currentUser.role === 'petugas') {
                    aksiPetugasHTML = `
                        <div class="mt-3 pt-3 border-t border-dashed border-gray-200 flex justify-end">
                            <button onclick="bukaAksiTindakLanjut(${aduan.id})" class="bg-blue-600 hover:bg-blue-700 text-white text-xs font-semibold px-3 py-1.5 rounded-lg shadow-xs transition cursor-pointer">
                                ⚙️ Tindak Lanjut
                            </button>
                        </div>
                    `;
                }

                let logTindakLanjutHTML = '';
                if (aduan.catatanPetugas || aduan.waktuTindakLanjut) {
                    logTindakLanjutHTML = `
                        <div class="mt-2 p-3 bg-white border border-gray-200 rounded-lg text-xs text-gray-700">
                            <div class="flex justify-between font-semibold text-gray-800 mb-1">
                                <span class="text-blue-600">🛠️ Progres Penanganan:</span>
                                <span class="text-gray-400 font-normal">${aduan.waktuTindakLanjut || ''}</span>
                            </div>
                            <p class="italic text-gray-600">"${aduan.catatanPetugas || 'Status diperbarui oleh petugas.'}"</p>
                        </div>
                    `;
                }

                // Element tampilan Foto Bukti jika ada
                let fotoHTML = aduan.foto ? `
                    <div class="mt-2">
                        <p class="text-xs font-medium text-gray-700 mb-1">Foto Bukti:</p>
                        <img src="${aduan.foto}" class="max-w-xs h-32 object-cover rounded-lg border shadow-xs cursor-pointer hover:opacity-90" onclick="window.open('${aduan.foto}', '_blank')">
                    </div>
                ` : '';

                // Element Maps Link Google Maps berbasis Koordinat
                let mapsHTML = aduan.koordinat ? `
                    <div class="mt-1">
                        <a href="https://www.google.com/maps/search/?api=1&query=${aduan.koordinat}" target="_blank" class="inline-flex items-center text-xs text-blue-600 hover:underline font-medium">
                            📍 Lihat di Google Maps (${aduan.koordinat})
                        </a>
                    </div>
                ` : '';

                card.innerHTML = `
                    <div class="flex justify-between items-start">
                        <div>
                            <span class="text-xs font-semibold text-gray-500">${aduan.tanggal}</span>
                            <h3 class="font-bold text-gray-800 text-lg mt-0.5">${aduan.lokasi}</h3>
                            ${mapsHTML}
                        </div>
                        <span class="text-xs font-bold px-2.5 py-1 rounded-full ${statusClass}">
                            ${aduan.status}
                        </span>
                    </div>
                    <p class="text-sm text-gray-600"><span class="font-medium text-gray-700">Keterangan:</span> ${aduan.keterangan || '-'}</p>
                    
                    ${fotoHTML}
                    ${logTindakLanjutHTML}

                    <div class="pt-2 border-t border-gray-200 text-xs text-gray-500 flex justify-between items-center">
                        <span>Oleh: <strong>${aduan.nama}</strong></span>
                        <span>Kontak: ${aduan.kontak.substring(0, 5)}***</span>
                    </div>
                    ${aksiPetugasHTML}
                `;
                daftarAduan.appendChild(card);
            });
        }

        window.bukaAksiTindakLanjut = function(aduanId) {
            const aduan = databaseAduan.find(a => a.id === aduanId);
            if (!aduan) return;

            const statusBaru = prompt(`Ubah status laporan di ${aduan.lokasi}:\nTulis angka pilihan:\n1. Menunggu\n2. Diproses\n3. Selesai`, 
                aduan.status === "Menunggu" ? "2" : aduan.status === "Diproses" ? "3" : "3"
            );
            if (statusBaru === null) return;

            let statusString = aduan.status;
            if (statusBaru === "1") statusString = "Menunggu";
            if (statusBaru === "2") statusString = "Diproses";
            if (statusBaru === "3") statusString = "Selesai";

            const catatan = prompt(`Masukkan catatan progres penanganan:`, aduan.catatanPetugas || "");
            if (catatan === null) return;

            aduan.status = statusString;
            aduan.catatanPetugas = catatan.trim();
            aduan.waktuTindakLanjut = new Date().toLocaleString('id-ID', { dateStyle: 'short', timeStyle: 'short' });

            localStorage.setItem('pju_aduan', JSON.stringify(databaseAduan));
            renderAduan();
            alert('Aksi tindak lanjut berhasil diperbarui!');
        }

        // --- SUBMIT ADUAN BARU ---
        formAduan.addEventListener('submit', function(e) {
            e.preventDefault();

            const lokasi = document.getElementById('lokasi').value;
            const keterangan = document.getElementById('keterangan').value;
            const koordinat = koordinatInput.value;

            if (!koordinat) {
                alert('Silakan pilih titik lokasi lampu padam terlebih dahulu pada peta!');
                return;
            }

            const aduanBaru = {
                id: Date.now(),
                nama: currentUser.nama,   
                kontak: currentUser.kontak, 
                lokasi: lokasi,
                koordinat: koordinat,
                foto: fotoBase64,
                keterangan: keterangan,
                tanggal: new Date().toLocaleString('id-ID', { dateStyle: 'medium', timeStyle: 'short' }),
                status: "Menunggu",
                catatanPetugas: "",
                waktuTindakLanjut: ""
            };

            databaseAduan.push(aduanBaru);
            localStorage.setItem('pju_aduan', JSON.stringify(databaseAduan));

            // Reset Form & Media
            formAduan.reset();
            fotoBase64 = "";
            fotoPreviewContainer.classList.add('hidden');
            if (marker) {
                map.removeLayer(marker);
                marker = null;
            }

            renderAduan();
            alert('Terima kasih! Laporan Anda dengan bukti foto dan koordinat maps berhasil dikirim.');
        });

        checkSession();
    </script>
</body>
</html>

<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulasi Tekanan Hidrostatis Interaktif</title>
    <!-- Memuat Tailwind CSS untuk styling -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Gaya kustom untuk memastikan visualisasi berada di tengah dan responsif */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f4f7f9;
        }

        /* Container untuk Pipa */
        #pipe-container {
            width: 150px;
            height: 400px;
            border: 4px solid #3b82f6; /* Batas pipa */
            border-radius: 10px;
            position: relative;
            /* Penting: Set overflow ke visible agar pancaran air (jet) terlihat di luar pipa */
            overflow: visible; 
            background-color: #dbeafe; /* Latar belakang pipa */
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }

        /* Air di dalam Pipa */
        #water-level {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            background-color: #38bdf8; /* Air */
            transition: height 0.3s ease-in-out;
        }

        /* Lubang */
        .hole {
            position: absolute;
            right: 0px; /* Tepat di tepi pipa */
            width: 8px;
            height: 8px;
            background-color: #ef4444; /* Merah untuk lubang */
            border-radius: 50%;
            transform: translateY(-50%) translateX(50%); /* Posisikan agar setengah lubang keluar dari pipa */
            z-index: 10;
            transition: bottom 0.3s ease-in-out; /* Animasi perpindahan lubang */
        }

        /* Pancaran Air */
        .jet {
            position: absolute;
            left: 4px; /* Mulai dari pusat lubang visual */
            top: 50%;
            height: 2px;
            background-color: rgba(60, 150, 255, 0.8);
            border-radius: 2px;
            box-shadow: 0 0 5px rgba(60, 150, 255, 0.6);
            transition: width 0.3s ease-out;
            transform: translateY(-50%);
            z-index: 5;
            /* Transform origin memastikan pancaran memanjang ke kanan */
            transform-origin: left center;
        }

        /* Style untuk tanda ukur pada ruler */
        .ruler-mark {
            width: 1px;
            background-color: #4b5563;
            position: absolute;
            bottom: 0;
        }

        .ruler-mark-lg { height: 15px; } /* Untuk kelipatan 10 cm */
        .ruler-mark-md { height: 10px; } /* Untuk kelipatan 5 cm */
        .ruler-mark-sm { height: 5px; } /* Untuk kelipatan 1 cm */

    </style>
</head>
<body class="flex flex-col items-center justify-center min-h-screen p-4">

    <div class="max-w-6xl w-full bg-white p-8 rounded-xl shadow-2xl">
        <h1 class="text-3xl font-bold text-center text-blue-700 mb-6">
            Simulasi Interaktif Tekanan Hidrostatis
        </h1>
        <p class="text-center text-gray-600 mb-8">
            Atur ketinggian air dan kedudukan lubang. Amati bahwa jarak pancaran (X) berbanding lurus dengan kedalaman air ($\mathbf{\sqrt{h}}$) dari permukaan.
        </p>

        <!-- Area Simulasi, diperluas untuk menampung penggaris 100 cm -->
        <div class="flex flex-col lg:flex-row items-start justify-center gap-10">

            <!-- Kontrol Input -->
            <div class="w-full lg:w-1/3 flex flex-col items-center p-4 rounded-lg bg-gray-50 shadow-inner">
                <h3 class="text-xl font-semibold text-gray-700 mb-4 border-b pb-2 w-full text-center">Pengaturan Simulasi (dalam Sentimeter)</h3>
                
                <!-- Ketinggian Air -->
                <label for="waterInput" class="w-full text-md font-semibold text-gray-700 mb-2">
                    1. Ketinggian Air Total (H): <span id="waterHeightValue">20.0</span> cm
                </label>
                <input type="range" id="waterInput" min="0" max="38" value="20" step="0.5" class="w-full h-2 bg-blue-400 rounded-lg appearance-none cursor-pointer mb-6">

                <!-- Kedalaman Lubang 1 -->
                <label for="hole1Input" class="w-full text-md font-semibold text-gray-700 mb-2">
                    2. Kedudukan Lubang 1 (dari dasar): <span id="hole1HeightValue">4.0</span> cm
                </label>
                <input type="range" id="hole1Input" min="2" max="36" value="4" step="1" class="w-full h-2 bg-red-400 rounded-lg appearance-none cursor-pointer mb-6">

                <!-- Kedalaman Lubang 2 -->
                <label for="hole2Input" class="w-full text-md font-semibold text-gray-700 mb-2">
                    3. Kedudukan Lubang 2 (dari dasar): <span id="hole2HeightValue">18.0</span> cm
                </label>
                <input type="range" id="hole2Input" min="2" max="36" value="18" step="1" class="w-full h-2 bg-red-400 rounded-lg appearance-none cursor-pointer mb-6">

                <!-- Kedalaman Lubang 3 -->
                <label for="hole3Input" class="w-full text-md font-semibold text-gray-700 mb-2">
                    4. Kedudukan Lubang 3 (dari dasar): <span id="hole3HeightValue">32.0</span> cm
                </label>
                <input type="range" id="hole3Input" min="2" max="36" value="32" step="1" class="w-full h-2 bg-red-400 rounded-lg appearance-none cursor-pointer mb-6">
            </div>

            <!-- Pipa dan Tanah (Scene) - Disesuaikan untuk menampung penggaris 1000px -->
            <div class="relative flex items-end justify-start" style="width: 1150px; height: 450px;">
                
                <!-- Pipa Simulasi -->
                <div id="pipe-container" class="absolute bottom-[50px] left-[5px] z-10">

                    <!-- Air (diisi oleh JS) -->
                    <div id="water-level"></div>

                    <!-- Lubang 1 (Bawah) -->
                    <div class="hole" id="hole1">
                        <div class="jet" id="jet1"></div>
                    </div>

                    <!-- Lubang 2 (Tengah) -->
                    <div class="hole" id="hole2">
                        <div class="jet" id="jet2"></div>
                    </div>

                    <!-- Lubang 3 (Atas) -->
                    <div class="hole" id="hole3">
                        <div class="jet" id="jet3"></div>
                    </div>
                </div>
                
                <!-- Tanah/Ruler Pengukuran (100 cm = 1000px) -->
                <div id="ruler-ground" class="absolute bottom-0 left-[150px] h-[50px] bg-gray-200 border-t-4 border-gray-700 z-0" style="width: 1000px;">
                    <div class="absolute inset-0 flex items-end" id="ruler-marks">
                        <!-- Tanda ukur akan ditambahkan di sini oleh JS -->
                    </div>
                    <!-- Label Jarak (0 cm sampai 100 cm) -->
                    <div class="absolute top-0 w-full h-full text-xs font-mono text-gray-800 flex justify-between items-start pt-1 px-1">
                        <span class="absolute left-0 top-1 ml-1 font-bold">0 cm</span>
                        <span class="absolute left-[25%] top-1 -translate-x-1/2">25 cm</span>
                        <span class="absolute left-[50%] top-1 -translate-x-1/2 font-bold">50 cm</span>
                        <span class="absolute left-[75%] top-1 -translate-x-1/2">75 cm</span>
                        <span class="absolute right-0 top-1 mr-1 font-bold">100 cm</span>
                    </div>
                </div>
                <!-- Garis vertikal 0cm (tepi pipa) -->
                <div class="absolute bottom-[50px] left-[150px] w-0.5 h-[400px] bg-gray-700 z-10"></div>
            </div>
        </div>

        <p class="mt-8 text-sm text-center text-gray-500 italic">
            Kedalaman lubang (h) diukur dari permukaan air ke lubang. Jarak pancaran (X) diukur dari dinding pipa (0 cm pada ruler).
        </p>

    </div>

    <script>
        // Mendapatkan elemen-elemen DOM
        const waterInput = document.getElementById('waterInput');
        const waterLevelDiv = document.getElementById('water-level');
        const waterHeightValueSpan = document.getElementById('waterHeightValue');
        const rulerMarksDiv = document.getElementById('ruler-marks');

        const hole1Input = document.getElementById('hole1Input');
        const hole2Input = document.getElementById('hole2Input');
        const hole3Input = document.getElementById('hole3Input');
        const hole1HeightValueSpan = document.getElementById('hole1HeightValue');
        const hole2HeightValueSpan = document.getElementById('hole2HeightValue');
        const hole3HeightValueSpan = document.getElementById('hole3HeightValue');

        const hole1Div = document.getElementById('hole1');
        const hole2Div = document.getElementById('hole2');
        const hole3Div = document.getElementById('hole3');

        // Konstanta Konfigurasi Lubang
        const HOLE_CONFIG = [
            { input: hole1Input, div: hole1Div, valueSpan: hole1HeightValueSpan, jetId: 'jet1' },
            { input: hole2Input, div: hole2Div, valueSpan: hole2HeightValueSpan, jetId: 'jet2' },
            { input: hole3Input, div: hole3Div, valueSpan: hole3HeightValueSpan, jetId: 'jet3' }
        ];

        // KONSTANTA SKALA: 1 cm pada input/perhitungan = 10 px pada visualisasi
        const VISUAL_SCALE = 10; 
        
        // KONSTANTA TORRICELLI BARU (dihitung untuk mencapai 100 cm jarak pancaran pada h=38 cm)
        // K = 100 / sqrt(38) ≈ 16.22
        const TORRICELLI_FACTOR_CM = 16.22; 

        // Buat tanda ukur (ruler marks) secara dinamis
        function createRulerMarks() {
            rulerMarksDiv.innerHTML = '';
            // Ruler visual 1000px mewakili 100 cm (1000 / 10 = 100)
            const rulerWidth = 1000; 
            
            // Loop untuk setiap 1 cm (setiap 10px)
            for (let i = 0; i <= rulerWidth; i += 10) {
                let className = 'ruler-mark-sm';
                if (i % 100 === 0) { // Setiap 10 cm (100px)
                    className = 'ruler-mark-lg';
                } else if (i % 50 === 0) { // Setiap 5 cm (50px)
                    className = 'ruler-mark-md';
                }

                const mark = document.createElement('div');
                mark.className = `ruler-mark ${className}`;
                mark.style.left = `${i}px`;
                rulerMarksDiv.appendChild(mark);
            }
        }

        /**
         * Mengubah ketinggian air dan memperbarui panjang pancaran.
         */
        function updateSimulation() {
            // Nilai input kini dalam cm
            const currentWaterLevel_cm = parseFloat(waterInput.value); 
            
            // Perbarui tampilan nilai cm
            waterHeightValueSpan.textContent = currentWaterLevel_cm.toFixed(1);
            
            // Konversi ke piksel untuk CSS
            const currentWaterLevel_px = currentWaterLevel_cm * VISUAL_SCALE;

            // Memperbarui visualisasi air
            waterLevelDiv.style.height = `${currentWaterLevel_px}px`;
            
            HOLE_CONFIG.forEach(hole => {
                // Posisi lubang dari BAWAH pipa (dalam cm)
                const holeBottomPosition_cm = parseFloat(hole.input.value); 
                hole.valueSpan.textContent = holeBottomPosition_cm.toFixed(1);

                // Konversi ke piksel untuk CSS
                const holeBottomPosition_px = holeBottomPosition_cm * VISUAL_SCALE;

                // 1. Terapkan posisi baru ke lubang visual
                hole.div.style.bottom = `${holeBottomPosition_px}px`;

                const jetElement = document.getElementById(hole.jetId);

                // 2. Hitung Kedalaman (h) dalam cm
                // Kedalaman dihitung dari PERMUKAAN air ke lubang
                const depth_cm = currentWaterLevel_cm - holeBottomPosition_cm; 

                let jetLength_px = 0;

                if (depth_cm > 0) {
                    // 3. Hitung Jarak Pancaran (X) dalam cm menggunakan faktor skala
                    // X_cm = k * sqrt(h_cm)
                    const jetLength_cm = TORRICELLI_FACTOR_CM * Math.sqrt(depth_cm);
                    
                    // Konversi Jarak Pancaran ke piksel
                    jetLength_px = jetLength_cm * VISUAL_SCALE;
                    
                    if (jetLength_px > 1000) jetLength_px = 1000; // Batas maksimum pancaran (100 cm)
                    
                    jetElement.style.opacity = 1;
                    jetElement.style.backgroundColor = 'rgba(60, 150, 255, 0.8)';
                } else {
                    // Lubang di atas permukaan air
                    jetLength_px = 0;
                    jetElement.style.opacity = 0.2; 
                    jetElement.style.backgroundColor = 'transparent'; 
                }

                // 4. Perbarui Visual Pancaran
                jetElement.style.width = `${jetLength_px}px`;
            });
        }

        // Inisialisasi Ruler
        createRulerMarks();

        // Inisialisasi Simulasi
        updateSimulation();

        // Tambahkan event listener untuk mendeteksi perubahan pada slider
        waterInput.addEventListener('input', updateSimulation);
        hole1Input.addEventListener('input', updateSimulation);
        hole2Input.addEventListener('input', updateSimulation);
        hole3Input.addEventListener('input', updateSimulation);

    </script>
</body>
</html>

# https-raissalea.github.io-
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Raïssa Lea | Future Ingénieure</title>
    <style>
        :root {
            --bg: #f8f9fa;
            --card: #ffffff;
            --text: #2d3436;
            --btn: #0984e3;
            --accent: #6c5ce7;
        }

        body.dark {
            --bg: #0f172a;
            --card: #1e293b;
            --text: #f8fafc;
            --btn: #38bdf8;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', system-ui, sans-serif;
            background: var(--bg);
            color: var(--text);
            line-height: 1.6;
            transition: 0.3s;
        }

        /* Barre de Navigation */
        nav {
            display: flex;
            justify-content: center;
            gap: 15px;
            padding: 15px;
            background: var(--card);
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        nav button {
            padding: 10px 20px;
            border: none;
            border-radius: 30px;
            background: transparent;
            color: var(--text);
            font-weight: 600;
            cursor: pointer;
            transition: 0.3s;
        }

        nav button.active {
            background: var(--btn);
            color: white;
        }

        .container {
            max-width: 800px;
            margin: 30px auto;
            padding: 25px;
            background: var(--card);
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.05);
        }

        /* Section Bio */
        .bio-layout {
            display: flex;
            align-items: center;
            gap: 30px;
        }

        .profile-img {
            width: 180px;
            height: 180px;
            border-radius: 20px;
            object-fit: cover;
            border: 4px solid var(--btn);
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
        }

        /* Galerie */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }

        .photo-card {
            background: var(--bg);
            padding: 10px;
            border-radius: 12px;
            text-align: center;
        }

        .photo-card img {
            width: 100%;
            height: 150px;
            object-fit: cover;
            border-radius: 8px;
            cursor: pointer;
        }

        /* Tableau Responsif */
        .table-wrapper {
            overflow-x: auto;
            margin-top: 20px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 800px;
        }

        td {
            border: 1px solid #ddd;
            padding: 0;
        }

        td input {
            width: 100%;
            padding: 10px;
            border: none;
            background: transparent;
            color: var(--text);
            text-align: center;
        }

        /* Utilitaires */
        .content-section { display: none; }
        .show { display: block; animation: fadeIn 0.5s; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        .btn-add {
            width: 100%;
            padding: 12px;
            background: var(--btn);
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
            margin-top: 15px;
        }

        @media (max-width: 600px) {
            .bio-layout { flex-direction: column; text-align: center; }
            nav button { padding: 8px 12px; font-size: 13px; }
        }
    </style>
</head>
<body>

<nav id="mainNav">
    <button onclick="openSection('bio')" class="active">Ma Biographie</button>
    <button onclick="openSection('galerie')">Galerie Photos</button>
    <button onclick="openSection('tableau')">Données</button>
    <button onclick="toggleTheme()">🌙 Mode</button>
</nav>

<section id="bio" class="content-section show">
    <div class="container">
        <div class="bio-layout">
            <img src="https://via.placeholder.com/180" alt="Raïssa Lea" class="profile-img">
            <div class="bio-text">
                <h1 style="margin-top: 0;">Raïssa Lea</h1>
                <p>Née à <strong>Likasi</strong> le 23 juillet 2007. J'ai effectué mes études primaires et secondaires au <strong>Lycée Tuendelée</strong>.</p>
                <p>Passionnée par la technique, j'ai étudié la mécanique générale à <strong>Salama</strong>. Mon ambition est de devenir <strong>Ingénieure en Informatique</strong> à l'<strong>UNILU (ESI)</strong>.</p>
            </div>
        </div>
    </div>
</section>

<section id="galerie" class="content-section">
    <div class="container">
        <h2>📷 Ma Galerie par âge</h2>
        <div style="background: var(--bg); padding: 15px; border-radius: 10px;">
            <label>Tranche d'âge :</label>
            <select id="ageSelect" style="width: 100%; padding: 8px; margin: 10px 0;">
                <option value="0-5">0 à 5 ans</option>
                <option value="6-9">6 à 9 ans</option>
                <option value="10-14">10 à 14 ans</option>
                <option value="15-19">15 à 19 ans</option>
                <option value="20+">20 ans et plus</option>
            </select>
            <input type="file" id="photoInput" accept="image/*">
            <button class="btn-add" onclick="savePhoto()">Ajouter à ma collection</button>
        </div>
        <div id="galleryDisplay"></div>
    </div>
</section>

<section id="tableau" class="content-section">
    <div class="container">
        <h2>📊 Tableau de Suivi (6x16)</h2>
        <p><small>Note : Les données sont sauvegardées automatiquement.</small></p>
        <div class="table-wrapper">
            <table id="dataGrid"></table>
        </div>
    </div>
</section>

<script>
    // 1. GESTION DE LA NAVIGATION
    function openSection(id) {
        document.querySelectorAll('.content-section').forEach(s => s.classList.remove('show'));
        document.querySelectorAll('#mainNav button').forEach(b => b.classList.remove('active'));
        
        document.getElementById(id).classList.add('show');
        event.currentTarget.classList.add('active');
    }

    function toggleTheme() {
        document.body.classList.toggle('dark');
    }

    // 2. GESTION DE LA GALERIE
    let photosData = JSON.parse(localStorage.getItem("raissa_photos")) || {};

    function savePhoto() {
        const age = document.getElementById("ageSelect").value;
        const file = document.getElementById("photoInput").files[0];
        if (!file) return alert("Sélectionne une photo !");

        const reader = new FileReader();
        reader.onload = function(e) {
            if (!photosData[age]) photosData[age] = [];
            photosData[age].push(e.target.result);
            localStorage.setItem("raissa_photos", JSON.stringify(photosData));
            renderGallery();
        };
        reader.readAsDataURL(file);
    }

    function renderGallery() {
        const container = document.getElementById("galleryDisplay");
        container.innerHTML = "";
        for (let age in photosData) {
            container.innerHTML += `<h3>Âge : ${age}</h3>`;
            let grid = document.createElement('div');
            grid.className = 'gallery-grid';
            photosData[age].forEach((src, index) => {
                grid.innerHTML += `
                    <div class="photo-card">
                        <img src="${src}" onclick="window.open(this.src)">
                        <button onclick="deleteImg('${age}', ${index})" style="background:red; color:white; border:none; margin-top:5px; border-radius:4px; cursor:pointer;">Supprimer</button>
                    </div>`;
            });
            container.appendChild(grid);
        }
    }

    function deleteImg(age, index) {
        photosData[age].splice(index, 1);
        localStorage.setItem("raissa_photos", JSON.stringify(photosData));
        renderGallery();
    }

    // 3. GESTION DU TABLEAU (6x16)
    const tableEl = document.getElementById("dataGrid");
    let tableSave = JSON.parse(localStorage.getItem("raissa_table")) || {};

    for (let r = 0; r < 6; r++) {
        let row = tableEl.insertRow();
        for (let c = 0; c < 16; c++) {
            let cell = row.insertCell();
            let input = document.createElement("input");
            let cellId = `cell-${r}-${c}`;
            input.value = tableSave[cellId] || "";
            input.oninput = (e) => {
                tableSave[cellId] = e.target.value;
                localStorage.setItem("raissa_table", JSON.stringify(tableSave));
            };
            cell.appendChild(input);
        }
    }

    // Initialisation
    renderGallery();
</script>

</body>
</html>

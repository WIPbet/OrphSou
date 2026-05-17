<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Studio Analyse - Outil de Match</title>
    <style>
        /* BASE & THEME SOMBRE */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #121214;
            color: #e1e1e6;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            background-color: #1d1d22;
            padding: 25px;
            border-radius: 12px;
            box-shadow: 0 8px 24px rgba(0, 0, 0, 0.5);
        }

        h1, h2 {
            text-align: center;
            color: #00ff88;
        }

        /* CONFIGURATION DES GRIDES ET FORMULAIRES */
        .match-setup {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin-bottom: 25px;
        }

        .team-box {
            background-color: #282830;
            padding: 15px;
            border-radius: 8px;
            border-left: 4px solid #00ff88;
        }

        label {
            display: block;
            margin: 10px 0 5px;
            font-weight: bold;
            font-size: 14px;
        }

        input, select {
            width: 100%;
            padding: 10px;
            background-color: #121214;
            border: 1px solid #444;
            border-radius: 6px;
            color: #fff;
            box-sizing: border-box;
        }

        /* BOUTON D'ACTION */
        button {
            width: 100%;
            padding: 15px;
            background-color: #00ff88;
            color: #121214;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            transition: background 0.3s ease;
        }

        button:hover {
            background-color: #00cc6a;
        }

        /* BLOC DE RÉSULTAT (FICHE D'ANALYSE) */
        .result-box {
            margin-top: 30px;
            background-color: #282830;
            padding: 20px;
            border-radius: 8px;
            border: 1px solid #00ff88;
            display: none; /* Caché au départ */
        }

        .trend-badge {
            display: inline-block;
            padding: 8px 15px;
            background-color: #00ff88;
            color: #121214;
            font-weight: bold;
            border-radius: 20px;
            margin-top: 10px;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Studio Analyse Pro</h1>
        <p style="text-align: center; color: #aaa;">Saisissez les données pour générer la fiche technique.</p>

        <!-- Formulaire d'entrée des données -->
        <div class="match-setup">
            <!-- Équipe Domicile -->
            <div class="team-box">
                <h2>Équipe Domicile</h2>
                <label for="homeName">Nom de l'équipe :</label>
                <input type="text" id="homeName" placeholder="Ex: Arsenal">

                <label for="homeForm">Forme (5 derniers matchs) :</label>
                <input type="text" id="homeForm" placeholder="Ex: V-V-N-D-V">

                <label for="homeGoals">Buts marqués (Moyenne) :</label>
                <input type="number" id="homeGoals" step="0.1" placeholder="Ex: 2.1">
            </div>

            <!-- Équipe Extérieur -->
            <div class="team-box" style="border-left-color: #ff3b30;">
                <h2 style="color: #ff3b30;">Équipe Extérieur</h2>
                <label for="awayName">Nom de l'équipe :</label>
                <input type="text" id="awayName" placeholder="Ex: Chelsea">

                <label for="awayForm">Forme (5 derniers matchs) :</label>
                <input type="text" id="awayForm" placeholder="Ex: N-D-V-N-D">

                <label for="awayGoals">Buts marqués (Moyenne) :</label>
                <input type="number" id="awayGoals" step="0.1" placeholder="Ex: 1.4">
            </div>
        </div>

        <!-- Données communes (H2H et Tendance) -->
        <div style="background-color: #282830; padding: 15px; border-radius: 8px; margin-bottom: 20px;">
            <label for="h2h">Historique Confrontations Directes (H2H) :</label>
            <input type="text" id="h2h" placeholder="Ex: 3 victoires Arsenal, 1 nul, 1 victoire Chelsea">

            <label for="trend">Tendance finale estimée :</label>
            <select id="trend">
                <option value="Victoire Domicile">Victoire Équipe Domicile</option>
                <option value="Match Nul">Match Nul</option>
                <option value="Victoire Extérieur">Victoire Équipe Extérieur</option>
                <option value="Plus de 2.5 Buts">Plus de 2.5 Buts</option>
                <option value="Les deux équipes marquent">Les deux équipes marquent</option>
            </select>
        </div>

        <button onclick="genererAnalyse()">Générer la Fiche d'Analyse</button>

        <!-- Zone d'affichage du résultat -->
        <div class="result-box" id="resultBox">
            <h2 style="color: #00ff88; margin-top: 0;">Fiche de Match Générée</h2>
            <div id="analysisOutput"></div>
        </div>
    </div>

    <!-- Logique JavaScript pour rendre la page dynamique -->
    <script>
        function genererAnalyse() {
            // Récupération des valeurs saisies par l'utilisateur
            const homeName = document.getElementById('homeName').value || 'Équipe Domicile';
            const awayName = document.getElementById('awayName').value || 'Équipe Extérieur';
            const homeForm = document.getElementById('homeForm').value || 'Non renseignée';
            const awayForm = document.getElementById('awayForm').value || 'Non renseignée';
            const homeGoals = document.getElementById('homeGoals').value || '0';
            const awayGoals = document.getElementById('awayGoals').value || '0';
            const h2h = document.getElementById('h2h').value || 'Pas d\'historique récent';
            const trend = document.getElementById('trend').value;

            // Construction du texte de la fiche d'analyse
            const htmlResult = `
                <p><strong>Choc :</strong> <span style="color:#00ff88">${homeName}</span> contre <span style="color:#ff3b30">${awayName}</span></p>
                <hr style="border-color: #444;">
                <p><strong>Forme ${homeName} :</strong> ${homeForm} (Moyenne de buts : ${homeGoals})</p>
                <p><strong>Forme ${awayName} :</strong> ${awayForm} (Moyenne de buts : ${awayGoals})</p>
                <p><strong>Historique (H2H) :</strong> ${h2h}</p>
                <div class="trend-badge">🎯 Tendance : ${trend}</div>
            `;

            // Injection du texte dans la zone de résultat et affichage du bloc
            document.getElementById('analysisOutput').innerHTML = htmlResult;
            document.getElementById('resultBox').style.display = 'block';
        }
    </script>
</body>
</html>

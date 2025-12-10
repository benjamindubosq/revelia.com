<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Révélia recrute - Commercial / Business Developer</title>
    <style>
        /* --- CHARTE GRAPHIQUE & RESET --- */
        :root {
            --primary-dark: #050a1f; /* Bleu nuit profond du PDF */
            --accent-blue: #2a4b8c; /* Bleu plus clair pour les interactions */
            --text-white: #ffffff;
            --text-gray: #b0b0b0;
            --font-serif: 'Montserrat', sans-serif;
            --font-sans: 'Montserrat', sans-serif;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: var(--font-sans);
            background-color: var(--primary-dark);
            color: var(--text-white);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* --- TYPOGRAPHIE --- */
        h1, h2, h3 {
            font-family: var(--font-serif);
        }

        a { text-decoration: none; color: inherit; }
        ul { list-style: none; }

        /* --- ANIMATIONS --- */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .reveal-anim {
            animation: fadeIn 1s ease-out forwards;
        }

        /* --- HEADER / NAVIGATION --- */
        header {
            padding: 10px 50px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(5, 10, 31, 0.95);
            position: fixed;
            width: 100%;
            z-index: 1000;
            border-bottom: 1px solid rgba(255,255,255,0.1);
        }

        .logo-container img {
            height: 60px; 
            width: auto;
        }

        .cta-header {
            background-color: var(--text-white);
            color: var(--primary-dark);
            padding: 10px 25px;
            border-radius: 30px;
            font-weight: 700;
            transition: transform 0.3s;
        }

        .cta-header:hover { transform: scale(1.05); }

        /* --- HERO SECTION --- */
        .hero {
            height: 90vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            position: relative;
            background: radial-gradient(circle at center, #162447 0%, var(--primary-dark) 70%);
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 10px;
            letter-spacing: 2px;
        }

        .baseline {
            font-size: 1.5rem;
            font-style: italic;
            color: var(--text-gray);
            margin-bottom: 40px;
        }

        .job-title-badge {
            border: 1px solid var(--text-white);
            padding: 10px 30px;
            text-transform: uppercase;
            letter-spacing: 3px;
            margin-bottom: 20px;
            display: inline-block;
        }

        .scroll-down {
            position: absolute;
            bottom: 30px;
            animation: bounce 2s infinite;
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {transform: translateY(0);}
            40% {transform: translateY(-10px);}
            60% {transform: translateY(-5px);}
        }

        /* --- SECTION COMMUNE --- */
        section {
            padding: 80px 10%;
        }

        .section-title {
            font-size: 2.5rem;
            margin-bottom: 50px;
            border-left: 5px solid var(--text-white);
            padding-left: 20px;
        }

        /* --- AGENCE --- */
        .agence-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 50px;
            align-items: center;
        }

        .agence-text p {
            margin-bottom: 20px;
            font-size: 1.1rem;
        }

        .valeurs-list {
            display: flex;
            gap: 15px;
            flex-wrap: wrap;
            margin-top: 20px;
        }

        .valeur-tag {
            background: rgba(255,255,255,0.1);
            padding: 8px 20px;
            border-radius: 20px;
            font-size: 0.9rem;
            border: 1px solid rgba(255,255,255,0.2);
        }

        /* --- EQUIPE --- */
        .team-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-top: 40px;
        }

        .team-card {
            background: rgba(255,255,255,0.05);
            padding: 25px 15px;
            text-align: center;
            border-radius: 15px;
            transition: 0.3s;
            border: 1px solid rgba(255,255,255,0.05);
        }

        .team-card:hover {
            background: rgba(255,255,255,0.1);
            transform: translateY(-5px);
            border-color: var(--accent-blue);
        }

        .team-photo {
            width: 100px;
            height: 100px;
            object-fit: cover;
            border-radius: 50%;
            border: 3px solid var(--accent-blue);
            margin-bottom: 15px;
            background-color: #1a2a4a;
        }

        .team-role {
            color: var(--text-gray);
            font-size: 0.85rem;
            margin-top: 5px;
            font-style: italic;
        }

        /* --- REALISATIONS (SECTION PROJETS MISE A JOUR) --- */
        .projects-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .project-card {
            background: linear-gradient(145deg, #0a1128, #050a1f);
            border-radius: 15px;
            overflow: hidden;
            border: 1px solid rgba(255,255,255,0.1);
            transition: 0.3s;
            display: flex;
            flex-direction: column;
        }

        .project-card:hover {
            transform: scale(1.02);
            border-color: var(--text-white);
        }

        /* Style pour les images de projet */
        .project-img {
            width: 100%;
            height: 200px; /* Hauteur fixe pour que tout soit aligné */
            object-fit: cover;
            border-bottom: 1px solid rgba(255,255,255,0.1);
        }

        .project-content {
            padding: 25px;
            flex-grow: 1;
        }

        .project-content h4 {
            font-size: 1.3rem;
            margin-bottom: 15px;
            color: var(--text-white);
            font-weight: 700;
        }

        .project-content p {
            font-size: 0.95rem;
            color: var(--text-gray);
        }

        /* --- REFERENCES --- */
        .references-bar {
            background: rgba(255,255,255,0.03);
            text-align: center;
            padding: 40px 10%;
        }
        .ref-tags {
            display: flex;
            justify-content: center;
            gap: 30px;
            flex-wrap: wrap;
            margin-top: 20px;
        }
        .ref-item {
            font-family: var(--font-serif);
            font-size: 1.2rem;
            color: var(--text-gray);
        }

        /* --- FICHE DE POSTE --- */
        .job-details {
            background: var(--text-white);
            color: var(--primary-dark);
            border-radius: 20px;
            padding: 60px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .job-header {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 40px;
            border-bottom: 2px solid #eee;
            padding-bottom: 20px;
        }

        .job-meta {
            display: flex;
            gap: 20px;
            font-weight: 600;
            color: #555;
            margin-top: 10px;
        }

        .job-grid {
            display: grid;
            grid-template-columns: 1.5fr 1fr;
            gap: 60px;
        }

        .job-section h3 {
            font-family: var(--font-sans);
            font-weight: 700;
            text-transform: uppercase;
            margin-bottom: 20px;
            color: var(--primary-dark);
        }

        .job-section ul li {
            margin-bottom: 10px;
            position: relative;
            padding-left: 20px;
        }

        .job-section ul li::before {
            content: "•";
            color: var(--accent-blue);
            font-weight: bold;
            position: absolute;
            left: 0;
        }

        .skills-box {
            background: #f4f6fa;
            padding: 30px;
            border-radius: 10px;
        }

        .hard-soft-title {
            font-size: 0.9rem;
            color: #888;
            margin-top: 20px;
            margin-bottom: 10px;
            display: block;
        }

        /* --- FOOTER / APPLY --- */
        .apply-section {
            text-align: center;
            padding: 100px 20px;
        }

        .btn-apply {
            display: inline-block;
            background: linear-gradient(45deg, #ffffff, #e0e0e0);
            color: var(--primary-dark);
            padding: 20px 60px;
            font-size: 1.5rem;
            font-weight: bold;
            border-radius: 50px;
            transition: 0.4s;
            box-shadow: 0 0 20px rgba(255,255,255,0.2);
        }

        .btn-apply:hover {
            transform: scale(1.1);
            box-shadow: 0 0 40px rgba(255,255,255,0.4);
        }

        .deadline {
            margin-top: 20px;
            color: #ff6b6b;
            font-weight: 600;
        }

        footer {
            text-align: center;
            padding: 40px;
            border-top: 1px solid rgba(255,255,255,0.1);
            font-size: 0.8rem;
            color: var(--text-gray);
        }

        /* RESPONSIVE */
        @media (max-width: 768px) {
            .agence-grid, .job-grid, .team-container, .job-header {
                grid-template-columns: 1fr;
                flex-direction: column;
            }
            .hero h1 { font-size: 2.5rem; }
            .job-details { padding: 30px; }
            .logo-container img { height: 50px; }
        }
    </style>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;700&family=Playfair+Display:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
</head>
<body>

    <header>
        <div class="logo-container">
            <img src="logoreveliaRblanc.png" alt="Révélia Communication"> 
        </div>
        <a href="#postuler" class="cta-header">Nous rejoindre</a>
    </header>

    <section class="hero">
        <div class="reveal-anim">
            <div class="job-title-badge">Offre d'emploi</div>
            <h1>COMMERCIAL B2C <br>& BUSINESS DEVELOPER</h1>
            <p class="baseline">"Soyez vu, soyez Révélia."</p>
        </div>
        <div class="scroll-down">↓</div>
    </section>

    <section id="agence">
        <h2 class="section-title">L'Agence</h2>
        <div class="agence-grid">
            <div class="agence-text">
                <p><strong>Qui sommes-nous ?</strong></p>
                <p>Fondée en 2024, Révélia est née d'un constat simple : beaucoup de talents émergents n'ont personne pour gérer leur communication. Notre mission est d'accompagner les artistes, sportifs et créateurs de demain pour développer leur image et leur notoriété.</p>
                <p>Nous sommes une agence proche des individus, accessible et ambitieuse.</p>
                
                <div class="valeurs-list">
                    <span class="valeur-tag">Authenticité</span>
                    <span class="valeur-tag">Créativité</span>
                    <span class="valeur-tag">Proximité</span>
                    <span class="valeur-tag">Ambition</span>
                </div>
            </div>
            
            <div class="equipe">
                <h3>L'Équipe</h3>
                <div class="team-container">
                    <div class="team-card">
                        <img src="IMG_valentin.jpg" alt="Valentin Labrousse" class="team-photo">
                        <h4>Valentin</h4>
                        <div class="team-role">Responsable Communication</div>
                    </div>
                    <div class="team-card">
                        <img src="IMG_elouann.jpg" alt="Elouann Coffre" class="team-photo">
                        <h4>Elouann</h4>
                        <div class="team-role">Dir. Projet & Formateur</div>
                    </div>
                    <div class="team-card">
                        <img src="IMG_benjamin.jpg" alt="Benjamin Dubosq" class="team-photo">
                        <h4>Benjamin</h4>
                        <div class="team-role">Graphiste</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="realisations" style="background: rgba(255,255,255,0.02);">
        <h2 class="section-title">Ce que nous avons réalisé</h2>
        <p style="margin-bottom: 40px; color: var(--text-gray);">Découvrez nos dernières réalisations concrètes.</p>
        
        <div class="projects-grid">
            <div class="project-card">
                <img src="projet_petanque.jpg" alt="ESF Pétanque Falaise" class="project-img">
                <div class="project-content">
                    <h4>ESF Pétanque Falaise</h4>
                    <p>Refonte globale de la direction artistique (Logo, Charte, Réseaux). Création d'un événement "Tournoi avec Gros Lots" pour dynamiser le recrutement de nouveaux licenciés.</p>
                </div>
            </div>

            <div class="project-card">
                <img src="projet_fidelipatte.jpg" alt="Association Fidéli'patte" class="project-img">
                <div class="project-content">
                    <h4>Association Fidéli'patte</h4>
                    <p>Mise en lumière d'un service de Pet-Sitting. Stratégie de communication complète, gestion des réseaux sociaux et présence terrain au Marché de Noël de Caen.</p>
                </div>
            </div>

            <div class="project-card">
                <img src="projet_divers.jpg" alt="Autres projets Révélia" class="project-img">
                <div class="project-content">
                    <h4>Et bien d'autres projets...</h4>
                    <p>Nous multiplions les collaborations variées pour faire grandir nos clients. Chaque nouveau projet est une occasion de révéler un nouveau potentiel. Rejoignez-nous pour la suite !</p>
                </div>
            </div>
        </div>
    </section>

    <section class="references-bar">
        <h3>Nos références & Écosystème</h3>
        <div class="ref-tags">
            <div class="ref-item">Managers d'artistes émergents</div>
            <div class="ref-item">Coachs en communication</div>
            <div class="ref-item">Agences de Personal Branding</div>
        </div>
    </section>

    <section id="poste">
        <div class="job-details">
            <div class="job-header">
                <div>
                    <h2>Commercial / Business Developer (H/F)</h2>
                    <div class="job-meta">
                        <span>📍 Caen</span>
                        <span>💼 CDI</span>
                        <span>💰 25-30k€ + Variable</span>
                    </div>
                </div>
                </div>

            <div class="job-grid">
                <div class="job-section">
                    <h3>Vos Missions</h3>
                    <p style="margin-bottom: 20px;">
                        Révélia poursuit son développement. Pour aller encore plus loin, nous recherchons un·e commercial·e motivé·e, énergique, à l’aise avec l’humain et prêt·e à promouvoir notre mission auprès de nouveaux talents et partenaires.
                    </p>
                    <ul>
                        <li><strong>Prospection :</strong> Identifier et contacter des talents émergents (artistes, sportifs) ayant besoin d'accompagnement.</li>
                        <li><strong>Négociation :</strong> Présenter nos offres de formation et de gestion d'image, et conclure les ventes.</li>
                        <li><strong>Développement :</strong> Créer des partenariats avec des managers et structures locales.</li>
                        <li><strong>Ambassadeur :</strong> Incarner les valeurs de Révélia lors d'événements et sur les réseaux sociaux.</li>
                    </ul>
                </div>

                <div class="skills-box">
                    <h3>Profil Recherché</h3>
                    
                    <span class="hard-soft-title">SAVOIR-FAIRE & COMPÉTENCES</span>
                    <ul>
                        <li>Techniques de vente & Négociation</li>
                        <li>Social Selling (LinkedIn, Instagram)</li>
                        <li>Maîtrise du CRM</li>
                        <li>Excellent niveau de français (Oral/Écrit)</li>
                    </ul>

                    <span class="hard-soft-title">SOFT SKILLS & QUALITÉS</span>
                    <ul>
                        <li><strong>Audace :</strong> Oser contacter des profils atypiques.</li>
                        <li><strong>Aisance relationnelle :</strong> Créer du lien facilement.</li>
                        <li><strong>Persévérance :</strong> Ne rien lâcher face aux refus.</li>
                        <li><strong>Intelligence émotionnelle :</strong> Comprendre les besoins des artistes.</li>
                        <li><strong>Autonomie :</strong> Savoir organiser sa prospection seul(e).</li>
                    </ul>

                    <span class="hard-soft-title">EXPÉRIENCE</span>
                    <p>Débutant accepté si "Gros potentiel". Une première expérience en vente ou en milieu culturel est un plus.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="postuler" class="apply-section">
        <h2 style="margin-bottom: 20px;">Prêt(e) à révéler des talents ?</h2>
        <p style="margin-bottom: 40px; font-size: 1.2rem;">Envoyez votre CV et vos lettres de motivations à Valentin (Responsable Communication).</p>
        
        <a href="mailto:recrutement@revelia.com?subject=Candidature Commercial Révélia" class="btn-apply">POSTULER MAINTENANT</a>
        
        <div class="deadline">
            ⚠️ Date limite de candidature : Vendredi 19 Décembre 2025
        </div>
    </section>

    <footer>
        <p>Révélia Communication © 2025 - Tous droits réservés.</p>
        <p>Projet réalisé dans le cadre de la Séance 10 - BUT Info Com IUT GON</p>
    </footer>

</body>
</html>

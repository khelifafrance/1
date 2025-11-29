
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>la formation BNSSA 2025 protection civile </title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', sans-serif;
      background: #0d0d0d;
      color: #fff;
      display: flex;
      flex-direction: column;
      align-items: center;
      min-height: 100vh;
      padding: 40px 20px;
      text-align: center;
    }

    h1 {
      font-size: 2.8em;
      margin-bottom: 20px;
      color: #ffcc00;
    }

    p {
      font-size: 1.2em;
      margin-bottom: 30px;
      color: #ccc;
    }

    .social-links {
      display: flex;
      flex-direction: row;
      flex-wrap: wrap;
      justify-content: center;
      gap: 20px;
      margin-bottom: 40px;
    }

    .social-links a {
      text-decoration: none;
      color: #fff;
      background: #1e1e1e;
      padding: 12px 20px;
      border-radius: 8px;
      border: 1px solid #ffcc00;
      transition: all 0.3s ease;
      font-size: 1em;
    }

    .social-links a:hover {
      background: #ffcc00;
      color: #000;
    }

    .contact {
      font-size: 1.1em;
      line-height: 1.6;
    }

    footer {
      margin-top: 50px;
      font-size: 0.9em;
      color: #777;
    }

    @media (max-width: 600px) {
      h1 {
        font-size: 2em;
      }

      .social-links a {
        font-size: 0.9em;
        padding: 10px 16px;
      }
    }
    .photo-gallery {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 40px;
}

.photo-gallery img {
  width: 120px;
  height: 120px;
  object-fit: cover;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(255, 204, 0, 0.3);
  transition: transform 0.3s ease;
}

.photo-gallery img:hover {
  transform: scale(1.05);
}

  </style>
</head>
<body>


    <title>Compte à rebours BNSSA</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      background-color: #000;
      color: #fff;
      margin-top: 50px;
    }
    #countdown {
      font-size: 50px;
      font-weight: bold;
    }
  </style>
</head>
<body>
  <h1>Formation BNSSA 2025  commence dans  ✨ :</h1>
  <div id="countdown"></div>

  <script>
    // Date de début de la formation (ici 23 jours à partir d'aujourd'hui)
    let endDate = new Date();
    endDate.setDate(endDate.getDate() + 23);

    function updateCountdown() {
      let now = new Date();
      let diff = endDate - now;

      if (diff <= 0) {
        document.getElementById("countdown").innerHTML = "La formation a commencé !";
        clearInterval(timer);
        return;
      }

      let days = Math.floor(diff / (1000 * 60 * 60 * 24));
      let hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
      let minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
      let seconds = Math.floor((diff % (1000 * 60)) / 1000);

      document.getElementById("countdown").innerHTML =
        days + "j " + hours + "h " + minutes + "m " + seconds + "s";
    }

    // Mise à jour toutes les secondes
    let timer = setInterval(updateCountdown, 1000);
    updateCountdown();
  </script>


  <p>Bienvenue sur formation BNSSA et l'entraineur aggoune khelifa 🌤️</p>

  <div class="social-links">
    <a href="https://www.facebook.com/share/1HhY8ZHsxs/" target="_blank">Facebook officiel  aggoune khelifa </a>
  </div>

  <div class="social-links">
    <a href="https://drive.google.com/file/d/1Qvnz5VGSoUgHTk42Na5Uevg42Wf7kXD3/view?usp=sharing/" target="_blank">coté théorique  </a>
     <a href="https://drive.google.com/file/d/17kSERPVfiwzg1SgXWeydHVCtZDICbCPN/view?usp=sharing/" target="_blank">QCM QUESTION BNSSA </a>
  </div>
 
    <p>📞 Téléphone : +33 745331145</p>
  </div>

  le formateur  Guillaume ROY resbonsable nautique protection civile .val-d'Oise.
  <footer>
    © 2025 Aggoune Khelifa – Tous droits réservés ❤️
  </footer>

</body> 
</html>

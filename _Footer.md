<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Book Virtual - Crée ton livre personnalisé</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 20px;
      background: #f4f4f4;
    }
    h1 {
      color: #2c3e50;
    }
    .form-section {
      background: white;
      padding: 20px;
      border-radius: 10px;
      margin-bottom: 20px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
    label, textarea, input {
      display: block;
      width: 100%;
      margin-top: 10px;
      margin-bottom: 20px;
    }
    button {
      padding: 10px 20px;
      background: #3498db;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    #bookDisplay {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }
  </style>
</head>
<body>

  <h1>📖 Book Virtual</h1>
  <p>Crée ton propre livre personnalisé virtuel en moins de 10 minutes !</p>

  <div class="form-section">
    <label for="title">Titre du livre :</label>
    <input type="text" id="title" placeholder="Ex : Mon aventure magique">

    <label for="author">Nom de l’auteur :</label>
    <input type="text" id="author" placeholder="Ton prénom ou pseudo">

    <label for="page1">Page 1 - Introduction :</label>
    <textarea id="page1" rows="4" placeholder="Commence ton histoire ici..."></textarea>

    <label for="page2">Page 2 - Développement :</label>
    <textarea id="page2" rows="4" placeholder="Continue ton récit..."></textarea>

    <label for="page3">Page 3 - Conclusion :</label>
    <textarea id="page3" rows="4" placeholder="Termine ton histoire..."></textarea>

    <button onclick="generateBook()">Créer le livre</button>
  </div>

  <div id="bookDisplay" style="display: none;">
    <h2 id="bookTitle"></h2>
    <h4 id="bookAuthor"></h4>
    <p><strong>Page 1 :</strong><br><span id="content1"></span></p>
    <p><strong>Page 2 :</strong><br><span id="content2"></span></p>
    <p><strong>Page 3 :</strong><br><span id="content3"></span></p>
  </div>

  <script>
    function generateBook() {
      document.getElementById('bookTitle').innerText = document.getElementById('title').value;
      document.getElementById('bookAuthor').innerText = "Par " + document.getElementById('author').value;
      document.getElementById('content1').innerText = document.getElementById('page1').value;
      document.getElementById('content2').innerText = document.getElementById('page2').value;
      document.getElementById('content3').innerText = document.getElementById('page3').value;
      document.getElementById('bookDisplay').style.display = 'block';
    }
  </script>

</body>
</html>


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Opera Style Start Page</title>
  <style>
    * {
      box-sizing: border-box;
    }
    
    body {
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', sans-serif;
      background: linear-gradient(135deg, #e0e0e0, #b0b0b0, #f5f5f5);
      height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
    }

    .search-container {
      margin-bottom: 40px;
    }

    .search-box {
      display: flex;
      align-items: center;
      background-color: rgb(255, 255, 255);
      border-radius: 30px;
      padding: 10px 20px;
      box-shadow: 0 4px 20px rgba(0,0,0,0.1);
      width: 400px;
      max-width: 90%;
    }

    .search-box img {
      width: 20px;
      margin-right: 10px;
    }

    .search-box input {
      border: none;
      outline: none;
      width: 100%;
      font-size: 16px;
      background: none;
    }

    .tile-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
      gap: 25px;
      padding: 0 20px;
      max-width: 700px;
      width: 100%;
      justify-items: center;
    }

    .tile {
      background-color: rgba(255, 255, 255, 0.85);
      backdrop-filter: blur(8px);
      border-radius: 20px;
      width: 100px;
      height: 100px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      box-shadow: 0 4px 10px rgba(0,0,0,0.1);
      transition: transform 0.2s;
      text-decoration: none;
      color: #333;
    }

    .tile:hover {
      transform: scale(1.25);
    }

    .tile img {
      width: 32px;
      height: 32px;
      margin-bottom: 8px;
    }

    .tile.add {
      font-size: 30px;
      font-weight: bold;
      color: #666;
    }
  </style>
</head>
<body>

  <!-- Search Bar -->
  <div class="search-container">
    <form action="https://www.google.com/search" method="GET" target="_blank" class="search-box">
      <img src="https://www.google.com/favicon.ico" alt="G">
      <input type="text" name="q" placeholder="Search the web">
    </form>
  </div>

  <!-- Speed Dial Tiles -->
  <div class="tile-grid">
    <a href="https://medium.com" class="tile" target="_blank">
      <img src="https://cdn.iconscout.com/icon/free/png-256/medium-47-433328.png" alt="Medium">
      <span>earthqueck</span>
    </a>
    <a href="https://www.twitch.tv" class="tile" target="_blank">
      <img src="https://static.twitchcdn.net/assets/favicon-32-e29e246c157142c94346.png" alt="Twitch">
      <span>Twitch</span>
    </a>
    <a href="https://www.reddit.com" class="tile" target="_blank">
      <img src="https://www.redditstatic.com/desktop2x/img/favicon/favicon-32x32.png" alt="Reddit">
      <span>Reddit</span>
    </a>
    <a href="https://twitter.com" class="tile" target="_blank">
      <img src="https://abs.twimg.com/favicons/twitter.2.ico" alt="X">
      <span>X</span>
    </a>
    <a href="https://www.airbnb.com" class="tile" target="_blank">
      <img src="https://a0.muscache.com/pictures/62c1ed6b-bb62-4c2a-863c-1fb33fa2c073.png" alt="Airbnb">
      <span>Airbnb</span>
    </a>
    <a href="https://www.youtube.com" class="tile" target="_blank">
      <img src="https://www.youtube.com/s/desktop/6e3e44b3/img/favicon_32x32.png" alt="YouTube">
      <span>YouTube</span>
    </a>
    <a href="https://www.netflix.com" class="tile" target="_blank">
      <img src="https://assets.nflxext.com/us/ffe/siteui/common/icons/nficon2016.ico" alt="Netflix">
      <span>Netflix</span>
    </a>
    <div class="tile add">
      +
      <div style="font-size: 12px; margin-top: 5px;">Add a site</div>
    </div>
  </div>

</body>
</html>
# practices

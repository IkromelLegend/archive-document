<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Архивные документы — Mirador</title>
  <link rel="stylesheet" href="https://unpkg.com/mirador@3/dist/mirador.css">
  <style>
    html, body { height: 100%; margin: 0; }
    #mirador { height: 100vh; }
  </style>
</head>
<body>
  <div id="mirador"></div>
  
  <script src="https://unpkg.com/mirador@3/dist/mirador.min.js"></script>
  <script>
    // Базовый URL для raw-файлов
    const BASE = "https://raw.githubusercontent.com/IkromelLegend/archive-document/main/";
    
    // Функция для кодирования кириллических имён файлов
    function manifestUrl(filename) {
      return BASE + encodeURIComponent(filename).replace(/%2F/g, "/");
    }

    // Инициализация Mirador
    Mirador.viewer({
      id: "mirador",
      selectedTheme: "light",
      
      // Каталог ресурсов (полка документов)
      catalog: [
        { manifestId: manifestUrl("ГАРФ_5325_9_30_27.json") },
        // Добавьте другие манифесты здесь:
        // { manifestId: manifestUrl("ГАРФ_5325_9_30_28.json") },
      ],
      
      // Окна, которые открываются сразу
      windows: [
        { manifestId: manifestUrl("ГАРФ_5325_9_30_27.json") }
      ],
      
      // Настройки языка
      language: "ru"
    });
  </script>
</body>
</html>

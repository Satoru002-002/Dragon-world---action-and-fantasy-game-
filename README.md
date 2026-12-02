<!DOCTYPE html>
<html lang="ta">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dragon World — Action & Fantasy Game</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    }

    body {
      background: #050814;
      color: #eef6ff;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Loading Screen (00:09 - 00:10 style) */
    #preloader {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, #0e1d42 0%, #040711 75%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      z-index: 999;
      transition: opacity 0.6s ease, visibility 0.6s ease;
    }

    #preloader.hidden {
      opacity: 0;
      visibility: hidden;
    }

    .loader-title {
      font-size: clamp(1.8rem, 4vw, 3rem);
      font-weight: 800;
      letter-spacing: 3px;
      color: #67e8f9;
      text-shadow: 0 0 20px rgba(56, 189, 248, 0.8);
      margin-bottom: 18px;
      text-align: center;
    }

    .progress-box {
      width: min(380px, 80vw);
      height: 12px;
      background: rgba(255, 255, 255, 0.12);
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid rgba(103, 232, 249, 0.4);
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #2563eb, #22d3ee, #34d399);
      transition: width 0.2s ease;
    }

    .progress-text {
      margin-top: 10px;
      font-size: 0.95rem;
      letter-spacing: 2px;
      color: #bae6fd;
    }

    /* Main Screens */
    .screen {
      display: none;
      min-height: 100vh;
      position: relative;
      padding: 28px;
    }

    .screen.active {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    /* Front Page / Title Screen */
    #title-screen {
      background:
        linear-gradient(to top, rgba(4, 8, 20, 0.92) 8%, rgba(6, 15, 38, 0.45) 55%, rgba(4, 8, 20, 0.78) 100%),
        /* உங்கள் பின்னணிப் படத்தை இங்கே இணைக்கவும்: url('dragon_world_bg.jpg') */
        radial-gradient(circle at 50% 30%, #1d4ed8 0%, #09132c 55%, #040712 100%);
      background-size: cover;
      background  

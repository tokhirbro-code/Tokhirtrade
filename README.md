<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mening Shaxsiy Chartim</title>
  <script src="https://cdn.jsdelivr.net/npm/klinecharts@9.8.12/dist/klinecharts.min.js"></script>
  <style>
    body { margin: 0; background-color: #151924; font-family: sans-serif; overflow: hidden; }
    #toolbar {
      height: 44px;
      background: #1e222d;
      display: flex;
      align-items: center;
      padding: 0 10px;
      gap: 8px;
      border-bottom: 1px solid #2a2e39;
    }
    button {
      background: #2a2e39;
      color: #d1d4dc;
      border: none;
      padding: 6px 12px;
      border-radius: 4px;
      font-size: 13px;
      cursor: pointer;
    }
    button.active { background: #2962ff; color: #fff; font-weight: bold; }
    #chart { width: 100vw; height: calc(100vh - 44px); }
  </style>
</head>
<body>
  <div id="toolbar">
    <button id="btn-BTCUSDT" class="active" onclick="changeSymbol('BTCUSDT')">BTC/USDT</button>
    <button id="btn-XAUUSDT" onclick="changeSymbol('XAUUSDT')">XAU/USD</button>
    <span style="color:#434651">|</span>
    <button id="tf-1m" class="active" onclick="changeInterval('1m')">1m</button>
    <button id="tf-5m" onclick="changeInterval('5m')">5m</button>
    <button id="tf-15m" onclick="changeInterval('15m')">15m</button>
    <button id="tf-1h" onclick="changeInterval('1h')">1h</button>
  </div>
  <div id="chart"></div>

  <script>
    const chart = klinecharts.init('chart');
    chart.createIndicator('MA', false, { id: 'candle_pane' });

    let currentSymbol = 'BTCUSDT';
    let currentInterval = '1m';
    let ws = null;

    function loadChart(symbol, interval) {
      // Eski jonli ulanishni yopish
      if (ws) { ws.close(); }

      // XAU/USD uchun Futures (fapi), BTC uchun Spot (api) manzili
      const isGold = symbol === 'XAUUSDT';
      const restUrl = isGold
        ? `https://fapi.binance.com/fapi/v1/klines?symbol=${symbol}&interval=${interval}&limit=200`
        : `https://api.binance.com/api/v3/klines?symbol=${symbol}&interval=${interval}&limit=200`;

      const wsUrl = isGold
        ? `wss://fstream.binance.com/market/ws/${symbol.toLowerCase()}@kline_${interval}`
        : `wss://stream.binance.com:9443/ws/${symbol.toLowerCase()}@kline_${interval}`;

      // 1. Tarixiy 200 ta shamchani yuklash
      fetch(restUrl)
        .then(res => res.json())
        .then(data => {
          const candles = data.map(d => ({
            timestamp: d[0],
            open: parseFloat(d[1]),
            high: parseFloat(d[2]),
            low: parseFloat(d[3]),
            close: parseFloat(d[4]),
            volume: parseFloat(d[5])
          }));
          chart.applyNewData(candles);

          // 2. Jonli WebSocket oqimini ulash
          ws = new WebSocket(wsUrl);
          ws.onmessage = (event) => {
            const msg = JSON.parse(event.data);
            const k = msg.k;
            chart.updateData({
              timestamp: k.t,
              open: parseFloat(k.o),
              high: parseFloat(k.h),
              low: parseFloat(k.l),
              close: parseFloat(k.c),
              volume: parseFloat(k.v)
            });
          };
        });
    }

    function changeSymbol(symbol) {
      currentSymbol = symbol;
      document.getElementById('btn-BTCUSDT').classList.toggle('active', symbol === 'BTCUSDT');
      document.getElementById('btn-XAUUSDT').classList.toggle('active', symbol === 'XAUUSDT');
      loadChart(currentSymbol, currentInterval);
    }

    function changeInterval(interval) {
      currentInterval = interval;
      ['1m', '5m', '15m', '1h'].forEach(tf => {
        document.getElementById('tf-' + tf).classList.toggle('active', tf === interval);
      });
      loadChart(currentSymbol, currentInterval);
    }

    // Sahifa ochilganda birinchi yuklash
    loadChart(currentSymbol, currentInterval);
  </script>
</body>
</html>

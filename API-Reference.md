<h1>📘 API Reference (FastAPI)</h1>
<h2>Overview</h2>
<p>The Crypto Trading Bot exposes a REST API built with <strong>FastAPI</strong> for programmatic access to trading functionality, portfolio management, and trade history.</p>
<p><strong>Base URL</strong>: <code>http://localhost:8000</code><br>
<strong>Documentation</strong>: <code>http://localhost:8000/docs</code> (Swagger UI)<br>
<strong>Alternative Docs</strong>: <code>http://localhost:8000/redoc</code> (ReDoc)</p>
<h2>API Structure</h2>
<pre><code>src.main_api:app --reload          # Main FastAPI application
└── routers/
    ├── predict.py      # Prediction endpoints
    └── trades.py       # Trade history endpoints
</code></pre>
<h2>Core Endpoints</h2>
<h3>Health Check</h3>
<p><strong>Endpoint</strong>: <code>GET /</code></p>
<p>Check API health status.</p>
<p><strong>Response</strong> (200 OK):</p>
<pre><code class="language-json">{
  "status": "ok",
  "version": "1.0.0-beta"
}
</code></pre>
<h3>Predictions</h3>
<p><strong>Endpoint</strong>: <code>POST /predict</code></p>
<p>Generate trading signal predictions.</p>
<p><strong>Request Body</strong>:</p>
<pre><code class="language-json">{
  "symbol": "BTCUSDT",
  "features": [65.2, 112.3, 108.2, 0.95, -0.12, ...]
}
</code></pre>
<p><strong>Response</strong> (200 OK):</p>
<pre><code class="language-json">{
  "signal": 1,
  "confidence": 0.75,
  "timestamp": "2026-02-19T14:30:00Z"
}
</code></pre>
<p><strong>Signal Values</strong>:</p>
<ul>
<li><code>-1</code>: SELL (Overbought)</li>
<li><code>0</code>: HOLD (Neutral)</li>
<li><code>1</code>: BUY (Oversold)</li>
</ul>
<p><strong>Error Responses</strong>:</p>
<pre><code class="language-json">// 400 Bad Request
{
  "detail": "Invalid features format"
}

// 422 Unprocessable Entity
{
  "detail": [
    {
      "loc": ["body", "features"],
      "msg": "Invalid input",
      "type": "value_error"
    }
  ]
}
</code></pre>
<h3>Trade History</h3>
<p><strong>Endpoint</strong>: <code>GET /trades</code></p>
<p>Retrieve trade history.</p>
<p><strong>Query Parameters</strong>:</p>
<ul>
<li><code>symbol</code> (string, optional): Filter by trading pair</li>
<li><code>limit</code> (integer, default=100): Number of records to return</li>
<li><code>offset</code> (integer, default=0): Number of records to skip</li>
</ul>
<p><strong>Example</strong>:</p>
<pre><code>GET /trades?symbol=BTCUSDT&amp;limit=50&amp;offset=0
</code></pre>
<p><strong>Response</strong> (200 OK):</p>
<pre><code class="language-json">{
  "trades": [
    {
      "id": 1,
      "symbol": "BTCUSDT",
      "side": "BUY",
      "quantity": 0.1,
      "price": 50000.0,
      "timestamp": "2026-02-19T10:30:00Z",
      "pnl": 234.50
    },
    {
      "id": 2,
      "symbol": "BTCUSDT",
      "side": "SELL",
      "quantity": 0.1,
      "price": 51234.50,
      "timestamp": "2026-02-19T14:30:00Z",
      "pnl": 234.50
    }
  ],
  "total": 2,
  "limit": 50,
  "offset": 0
}
</code></pre>
<h2>Authentication</h2>
<p><strong>Current</strong>: No authentication (development mode)</p>
<p><strong>Future</strong>: API key authentication planned for v1.1.0</p>
<h2>Rate Limiting</h2>
<p><strong>Current</strong>: None (development)</p>
<p><strong>Future</strong>: Rate limiting planned</p>
<h2>Pagination</h2>
<p>Endpoints support pagination with <code>limit</code> and <code>offset</code>:</p>
<pre><code>GET /trades?limit=50&amp;offset=0   # First 50 records
GET /trades?limit=50&amp;offset=50  # Next 50 records
</code></pre>
<h2>Error Handling</h2>
<p>All errors follow this format:</p>
<pre><code class="language-json">{
  "detail": "Error message",
  "status_code": 400,
  "timestamp": "2026-02-19T14:30:00Z"
}
</code></pre>
<p><strong>Common Status Codes</strong>:</p>
<ul>
<li><code>200</code>: Success</li>
<li><code>400</code>: Bad request</li>
<li><code>404</code>: Not found</li>
<li><code>422</code>: Validation error</li>
<li><code>500</code>: Server error</li>
</ul>
<hr>
<h2>GitHub Secrets (CI/CD)</h2>
<h3>For GitHub Actions</h3>
<p>Store sensitive data in GitHub repository secrets:</p>
<ol>
<li><strong>Go to</strong> Repository Settings → Secrets and variables → Actions</li>
<li><strong>Add Secret</strong>:
<ul>
<li>Name: <code>BINANCE_API_KEY</code></li>
<li>Value: Your actual key</li>
</ul>
</li>
<li><strong>Use in Workflow</strong>:
<pre><code class="language-yaml">- run: |    export BINANCE_API_KEY=${{ secrets.BINANCE_API_KEY }}    python src/test.py
</code></pre></li>
</ol>
<p><strong>Benefits</strong>:</p>
<ul>
<li>✅ Encrypted storage</li>
<li>✅ Only accessible in workflows</li>
<li>✅ Visible in logs as <code>***</code></li>
</ul>
<h2>Environment-Based Configuration</h2>
<h3>Development</h3>
<pre><code class="language-env">ENVIRONMENT=development
DEBUG=true
LOG_LEVEL=DEBUG
BINANCE_TESTNET=true
</code></pre>
<h3>Production</h3>
<pre><code class="language-env">ENVIRONMENT=production
DEBUG=false
LOG_LEVEL=INFO
BINANCE_TESTNET=false
</code></pre>
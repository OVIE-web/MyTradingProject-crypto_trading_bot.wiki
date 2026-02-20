<h1>📖 Contributing Guide</h1>
<h2>Code of Conduct</h2>
<p>This project and everyone participating in it is governed by our Code of Conduct. By participating, you are expected to uphold this code.</p>
<p><strong>Report unacceptable behavior</strong>: oviemsaniyo30@gmail.com</p>
<h2>Getting Started</h2>
<h3>Prerequisites</h3>
<ul>
<li>Python 3.12+</li>
<li>Git</li>
<li>Docker and Docker Compose (optional)</li>
<li>PostgreSQL 13+ (or use Docker)</li>
</ul>
<h3>Setup Development Environment</h3>
<pre><code class="language-bash"># Clone repository
git clone https://github.com/OVIE-web/MyTradingProject-crypto_trading_bot.git
cd MyTradingProject-crypto_trading_bot

# Create virtual environment
uv venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install UV
pip install uv

# Install dependencies
uv pip install -e ".[dev]"

# Start services
docker-compose up -d
</code></pre>
<h2>Development Workflow</h2>
<h3>1. Create Feature Branch</h3>
<pre><code class="language-bash"># Update main
git checkout main
git pull origin main

# Create feature branch
git checkout -b feature/your-feature-name
# Or for bugs:
git checkout -b bugfix/your-bug-fix
</code></pre>
<p><strong>Branch Naming</strong>:</p>
<ul>
<li><code>feature/add-rsi-indicator</code> - New feature</li>
<li><code>fix/database-connection-timeout</code> - Bug fix</li>
<li><code>docs/update-readme</code> - Documentation</li>
<li><code>refactor/simplify-model-training</code> - Code improvement</li>
</ul>
<h3>2. Make Your Changes</h3>
<ul>
<li>Write clean, well-documented code</li>
<li>Follow PEP 8 and project conventions</li>
<li>Add type hints to all functions</li>
<li>Write or update tests for your changes</li>
</ul>
<h3>3. Run Tests Locally</h3>
<pre><code class="language-bash"># Run all tests
uv run pytest -v

# Run specific test
uv run pytest tests/test_settings.py -v

# Format code
uv run ruff format src/ tests/

# Check linting
uv run ruff check src/ tests/

# Type checking
uv run mypy src/

# Check coverage
uv run pytest --cov=src --cov-report=html
</code></pre>
<h3>4. Commit Your Changes</h3>
<pre><code class="language-bash">git add .
git commit -m "feat: add new trading feature

- Implement feature X
- Add tests
- Update documentation"
</code></pre>
<h3>5. Push and Create Pull Request</h3>
<pre><code class="language-bash">git push origin feature/your-feature-name
</code></pre>
<p>Then create a Pull Request on GitHub.</p>
<h2>Commit Message Guidelines</h2>
<p>Follow <strong>Conventional Commits</strong> standard:</p>
<pre><code>&lt;type&gt;(&lt;scope&gt;): &lt;subject&gt;

&lt;body&gt;

&lt;footer&gt;
</code></pre>
<p><strong>Types</strong>:</p>
<ul>
<li><code>feat</code>: New feature</li>
<li><code>fix</code>: Bug fix</li>
<li><code>docs</code>: Documentation changes</li>
<li><code>style</code>: Code style (formatting, etc.)</li>
<li><code>refactor</code>: Code refactoring</li>
<li><code>perf</code>: Performance improvements</li>
<li><code>test</code>: Test additions/modifications</li>
<li><code>ci</code>: CI/CD configuration</li>
<li><code>chore</code>: Build, dependencies, tooling</li>
</ul>
<p><strong>Examples</strong>:</p>
<pre><code class="language-bash"># Feature
git commit -m "feat(trading): add RSI indicator calculation

- Implement RSI with configurable period
- Add unit tests for edge cases
- Update documentation"

# Bug fix
git commit -m "fix(db): resolve connection timeout issues

- Increase timeout threshold
- Add retry logic with backoff
- Fixes #123"

# Documentation
git commit -m "docs: update README with setup guide"
</code></pre>
<h2>Coding Standards</h2>
<h3>Type Hints</h3>
<pre><code class="language-python">from typing import Optional, List

def process_data(
    file_path: str,
    threshold: float = 0.5,
    tags: Optional[List[str]] = None,
) -&gt; dict[str, float]:
    """Process data file and return results.
    
    Args:
        file_path: Path to input CSV file
        threshold: Minimum confidence threshold
        tags: Optional list of tags to filter
        
    Returns:
        Dictionary containing processed results
    """
</code></pre>
<h3>Docstrings</h3>
<pre><code class="language-python">def calculate_rsi(prices: List[float], period: int = 14) -&gt; float:
    """Calculate Relative Strength Index (RSI) for price data.
    
    Args:
        prices: List of closing prices
        period: RSI calculation period (default: 14)
        
    Returns:
        RSI value between 0 and 100
        
    Raises:
        ValueError: If prices list is too short
        
    Example:
        &gt;&gt;&gt; prices = [100, 101, 102, 101, 100]
        &gt;&gt;&gt; rsi = calculate_rsi(prices, period=3)
        &gt;&gt;&gt; 0 &lt;= rsi &lt;= 100
        True
    """
</code></pre>
<h2>Testing Requirements</h2>
<h3>Coverage Targets</h3>
<ul>
<li>Aim for 70%+ code coverage</li>
<li>Critical paths should have 90%+ coverage</li>
<li>All public APIs must be tested</li>
</ul>
<h3>Test Structure</h3>
<pre><code class="language-python">import pytest

class TestFeatureName:
    """Test suite for feature_name module."""
    
    @pytest.fixture
    def sample_data(self):
        """Provide sample data for tests."""
        return {"key": "value"}
    
    def test_happy_path(self, sample_data):
        """Test successful operation."""
        result = function_under_test(sample_data)
        assert result == expected_value
    
    def test_error_handling(self):
        """Test error conditions."""
        with pytest.raises(ValueError):
            function_under_test(invalid_input)
</code></pre>
<h3>Running Tests</h3>
<pre><code class="language-bash"># All tests
uv run pytest -v

# Specific test
uv run pytest tests/test_settings.py::test_function -v

# With coverage
uv run pytest --cov=src --cov-report=html
</code></pre>
<h2>Pull Request Process</h2>
<h3>Before Submitting</h3>
<ol>
<li>
<p>Update with latest main:</p>
<pre><code class="language-bash">git fetch origin
git rebase origin/main
</code></pre>
</li>
<li>
<p>Run full test suite:</p>
<pre><code class="language-bash">uv run pytest -v
uv run ruff check src/ tests/
uv run mypy src/
</code></pre>
</li>
<li>
<p>Update documentation if needed</p>
</li>
<li>
<p>Ensure all tests pass in GitHub Actions</p>
</li>
</ol>
<h3>PR Description Template</h3>
<pre><code class="language-markdown">## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Related Issues
Fixes #123

## Testing
- [ ] Unit tests added
- [ ] Integration tests added
- [ ] All tests passing locally

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] No breaking changes (or documented)
</code></pre>
<h3>Review Process</h3>
<ul>
<li>At least one maintainer review required</li>
<li>All conversations must be resolved</li>
<li>All checks (tests, linting, type checking) must pass</li>
<li>CI/CD pipeline must be green</li>
</ul>
<h2>Reporting Issues</h2>
<h3>Before Reporting</h3>
<ul>
<li>Check existing issues to avoid duplicates</li>
<li>Update to the latest version</li>
<li>Search closed issues for similar problems</li>
</ul>
<h3>Issue Format</h3>
<p>Include:</p>
<ul>
<li><strong>Title</strong>: Clear, descriptive summary</li>
<li><strong>Environment</strong>: Python version, OS, Docker version</li>
<li><strong>Reproduction Steps</strong>: Step-by-step to reproduce</li>
<li><strong>Expected Behavior</strong>: What should happen</li>
<li><strong>Actual Behavior</strong>: What actually happens</li>
<li><strong>Error Messages</strong>: Full stack traces</li>
<li><strong>Logs</strong>: Relevant log output</li>
<li><strong>Screenshots</strong>: If applicable</li>
</ul>
<h2>Recognition</h2>
<p>Contributors will be recognized in:</p>
<ul>
<li>Release notes</li>
<li>Contributors list in README</li>
<li>Commit history</li>
</ul>
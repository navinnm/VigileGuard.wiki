<html><head></head><body><h1>Welcome to the VigileGuard Wiki! 🛡️</h1>
<p>VigileGuard is a comprehensive Linux security audit tool designed to help system administrators and security professionals identify potential vulnerabilities and security misconfigurations in Linux environments.</p>
<h2>📚 Quick Navigation</h2>
<ul>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#getting-started">🚀 Getting Started</a></li>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#installation">📦 Installation</a></li>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#usage-guide">🔧 Usage Guide</a></li>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#docker-usage">🐳 Docker Usage</a></li>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#configuration">⚙️ Configuration</a></li>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#security-checks">🔍 Security Checks</a></li>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#output-formats">📊 Output Formats</a></li>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#cicd-integration">🛠️ CI/CD Integration</a></li>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#contributing">🤝 Contributing</a></li>
<li><a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#troubleshooting">🆘 Troubleshooting</a></li>
</ul>
<hr>
<h2>🚀 Getting Started</h2>
<p>VigileGuard performs automated security audits of Linux systems, checking for:</p>
<ul>
<li>File permission vulnerabilities</li>
<li>User account security issues</li>
<li>SSH configuration problems</li>
<li>System information gathering</li>
<li>And much more!</li>
</ul>
<h3>Quick Start</h3>
<pre><code class="language-bash"># Install VigileGuard
pip install vigileguard-security

# Run a basic security scan
vigileguard

# Generate a detailed JSON report
vigileguard --format json --output security-report.json
</code></pre>
<hr>
<h2>📦 Installation</h2>
<h3>Method 1: PyPI Installation (Recommended)</h3>
<pre><code class="language-bash">pip install vigileguard-security
</code></pre>
<h3>Method 2: From Source</h3>
<pre><code class="language-bash">git clone https://github.com/navinnm/VigileGuard.git
cd VigileGuard
pip install -r requirements.txt
python vigileguard.py --help
</code></pre>
<h3>Method 3: Docker</h3>
<pre><code class="language-bash">docker pull vigileguard:latest
docker run --rm vigileguard:latest --help
</code></pre>
<h3>Method 4: Install Script</h3>
<pre><code class="language-bash">curl -sSL https://raw.githubusercontent.com/navinnm/VigileGuard/main/install.sh | bash
</code></pre>
<h3>Requirements</h3>
<ul>
<li><strong>Python</strong>: 3.8 or higher</li>
<li><strong>Operating System</strong>: Linux (Ubuntu, Debian, CentOS, RHEL, etc.)</li>
<li><strong>Privileges</strong>: Some checks require elevated privileges</li>
</ul>
<hr>
<h2>🔧 Usage Guide</h2>
<h3>Basic Commands</h3>
<pre><code class="language-bash"># Display help
vigileguard --help

# Show version
vigileguard --version

# Basic security scan (console output)
vigileguard

# Scan with JSON output
vigileguard --format json

# Save report to file
vigileguard --format json --output /path/to/report.json

# Use custom configuration
vigileguard --config /path/to/custom-config.yaml

# Enable debug output
vigileguard --debug
</code></pre>
<h3>Command Line Options</h3>

Option | Description | Example
-- | -- | --
--help | Show help message | vigileguard --help
--version | Show version info | vigileguard --version
--config, -c | Custom config file | vigileguard -c config.yaml
--output, -o | Output file path | vigileguard -o report.json
--format, -f | Output format | vigileguard -f json
--debug | Enable debug mode | vigileguard --debug


<h3>Custom Rules</h3>
<pre><code class="language-yaml">custom_rules:
  file_permissions:
    suspicious_executables:
      - "/tmp/*"
      - "/var/tmp/*"
    
  user_accounts:
    allowed_shells:
      - "/bin/bash"
      - "/bin/sh"
      - "/bin/zsh"
    
  ssh_config:
    required_settings:
      PermitRootLogin: "no"
      PasswordAuthentication: "no"
</code></pre>
<hr>
<h2>🔍 Security Checks</h2>
<h3>File Permission Checks</h3>
<ul>
<li><strong>World-writable files</strong>: Identifies files writable by everyone</li>
<li><strong>SUID/SGID binaries</strong>: Finds potentially dangerous elevated privilege files</li>
<li><strong>Sensitive file permissions</strong>: Checks <code>/etc/passwd</code>, <code>/etc/shadow</code>, etc.</li>
<li><strong>Home directory permissions</strong>: Validates user home directory security</li>
</ul>
<h3>User Account Checks</h3>
<ul>
<li><strong>Empty passwords</strong>: Identifies accounts without passwords</li>
<li><strong>Duplicate UIDs</strong>: Finds users with identical user IDs</li>
<li><strong>Sudo configuration</strong>: Checks for overly permissive sudo rules</li>
<li><strong>Password policies</strong>: Validates password strength requirements</li>
</ul>
<h3>SSH Configuration Checks</h3>
<ul>
<li><strong>Root login</strong>: Checks if root SSH access is disabled</li>
<li><strong>Password authentication</strong>: Validates key-based authentication</li>
<li><strong>Protocol version</strong>: Ensures only SSH v2 is used</li>
<li><strong>Host key permissions</strong>: Verifies SSH host key security</li>
</ul>
<h3>System Information Checks</h3>
<ul>
<li><strong>OS version</strong>: Identifies end-of-life operating systems</li>
<li><strong>Kernel version</strong>: Checks for outdated kernels</li>
<li><strong>Running services</strong>: Detects potentially risky services</li>
<li><strong>Network configuration</strong>: Reviews network security settings</li>
</ul>
<hr>
<h2>📊 Output Formats</h2>
<h3>Console Output</h3>
<pre><code class="language-bash">vigileguard --format console
</code></pre>
<ul>
<li>Rich, colorized terminal output</li>
<li>Real-time progress indicators</li>
<li>Severity-based color coding</li>
<li>Detailed recommendations</li>
</ul>
<h3>JSON Output</h3>
<pre><code class="language-bash">vigileguard --format json --output report.json
</code></pre>
<pre><code class="language-json">{
  "scan_info": {
    "timestamp": "2025-06-11T10:30:00Z",
    "tool": "VigileGuard",
    "version": "1.0.3",
    "hostname": "server01"
  },
  "summary": {
    "total_findings": 15,
    "by_severity": {
      "CRITICAL": 2,
      "HIGH": 5,
      "MEDIUM": 6,
      "LOW": 2
    }
  },
  "findings": [
    {
      "category": "File Permissions",
      "severity": "HIGH",
      "title": "World-writable files found",
      "description": "Found 3 world-writable files in system directories",
      "recommendation": "Remove world-write permissions: chmod o-w &lt;filename&gt;",
      "details": {
        "files": ["/tmp/test.txt", "/var/log/app.log"]
      }
    }
  ]
}
</code></pre>
<hr>
<h2>🛠️ CI/CD Integration</h2>
<h3>GitHub Actions</h3>
<pre><code class="language-yaml">name: Security Audit
on: [push, pull_request, schedule]

jobs:
  security-audit:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Run VigileGuard Security Audit
      run: |
        pip install vigileguard-security
        vigileguard --format json --output security-report.json
        
    - name: Upload Security Report
      uses: actions/upload-artifact@v4
      with:
        name: security-report
        path: security-report.json
</code></pre>
<h3>Jenkins Pipeline</h3>
<pre><code class="language-groovy">pipeline {
    agent any
    stages {
        stage('Security Audit') {
            steps {
                sh 'pip install vigileguard-security'
                sh 'vigileguard --format json --output security-report.json'
                archiveArtifacts artifacts: 'security-report.json'
            }
        }
    }
}
</code></pre>
<h3>GitLab CI</h3>
<pre><code class="language-yaml">security_audit:
  stage: test
  script:
    - pip install vigileguard-security
    - vigileguard --format json --output security-report.json
  artifacts:
    reports:
      junit: security-report.json
    paths:
      - security-report.json
</code></pre>
<hr>
<h2>🤝 Contributing</h2>
<h3>Development Setup</h3>
<pre><code class="language-bash"># Clone the repository
git clone https://github.com/navinnm/VigileGuard.git
cd VigileGuard

# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install development dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Run tests
pytest tests/

# Run linting
black vigileguard.py
flake8 vigileguard.py
mypy vigileguard.py
</code></pre>
<h3>Adding New Security Checks</h3>
<ol>
<li><strong>Create a new checker class</strong>:</li>
</ol>
<pre><code class="language-python">class MySecurityChecker(SecurityChecker):
    def check(self) -&gt; List[Finding]:
        # Implement your security logic
        pass
</code></pre>
<ol start="2">
<li><strong>Add to the audit engine</strong>:</li>
</ol>
<pre><code class="language-python">self.checkers.append(MySecurityChecker())
</code></pre>
<ol start="3">
<li><strong>Write tests</strong>:</li>
</ol>
<pre><code class="language-python">def test_my_security_checker():
    checker = MySecurityChecker()
    findings = checker.check()
    assert len(findings) &gt;= 0
</code></pre>
<h3>Pull Request Guidelines</h3>
<ol>
<li>Fork the repository</li>
<li>Create a feature branch</li>
<li>Write tests for new functionality</li>
<li>Ensure all tests pass</li>
<li>Update documentation</li>
<li>Submit pull request</li>
</ol>
<hr>
<h2>🆘 Troubleshooting</h2>
<h3>Common Issues</h3>
<h4>Permission Denied Errors</h4>
<pre><code class="language-bash"># Run with sudo for privileged checks
sudo vigileguard

# Or use Docker with host access
docker run --rm --privileged -v /:/host:ro vigileguard:latest
</code></pre>
<h4>Missing Dependencies</h4>
<pre><code class="language-bash"># Install missing Python packages
pip install -r requirements.txt

# Install system dependencies
sudo apt-get update
sudo apt-get install python3-dev
</code></pre>
<h4>Configuration Errors</h4>
<pre><code class="language-bash"># Validate configuration file
python -c "import yaml; yaml.safe_load(open('config.yaml'))"

# Use default configuration
vigileguard --config /dev/null
</code></pre>
<h4>Docker Issues</h4>
<pre><code class="language-bash"># Check Docker daemon
docker version

# Rebuild image
docker build --no-cache -t vigileguard:latest .

# Check container logs
docker logs &lt;container_id&gt;
</code></pre>
<h3>Debug Mode</h3>
<pre><code class="language-bash"># Enable debug output
vigileguard --debug

# Check specific components
VIGILEGUARD_DEBUG=1 vigileguard --format console
</code></pre>
<h3>Log Analysis</h3>
<pre><code class="language-bash"># Check system logs
sudo journalctl -u vigileguard

# Monitor real-time logs
tail -f /var/log/vigileguard.log
</code></pre>
<hr>
<h2>📖 Additional Resources</h2>
<h3>Documentation</h3>
<ul>
<li><a href="https://claude.ai/chat/Security-Best-Practices">Security Best Practices</a></li>
<li><a href="https://claude.ai/chat/Advanced-Configuration">Advanced Configuration</a></li>
<li><a href="https://claude.ai/chat/Custom-Rules">Custom Rules Guide</a></li>
<li><a href="https://claude.ai/chat/API-Reference">API Reference</a></li>
</ul>
<h3>Community</h3>
<ul>
<li><a href="https://github.com/navinnm/VigileGuard/discussions">GitHub Discussions</a></li>
<li><a href="https://github.com/navinnm/VigileGuard/issues">Issue Tracker</a></li>
<li><a href="https://github.com/navinnm/VigileGuard/blob/main/SECURITY.md">Security Policy</a></li>
</ul>
<h3>Examples</h3>
<ul>
<li><a href="https://claude.ai/chat/Examples/Reports">Example Reports</a></li>
<li><a href="https://claude.ai/chat/Examples/Configs">Configuration Templates</a></li>
<li><a href="https://claude.ai/chat/Examples/CICD">CI/CD Templates</a></li>
</ul>
<hr>
<h2>📄 License</h2>
<p>VigileGuard is released under the <a href="https://github.com/navinnm/VigileGuard/blob/main/LICENSE">MIT License</a>.</p>
<hr>
<h2>🙏 Acknowledgments</h2>
<ul>
<li>Security research community</li>
<li>Open source contributors</li>
<li>Linux security best practices guides</li>
<li>OWASP security guidelines</li>
</ul>
<hr>
<p><strong>Need help?</strong> Check our <a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#troubleshooting">Troubleshooting Guide</a> or <a href="https://github.com/navinnm/VigileGuard/issues">open an issue</a>.</p>
<p><strong>Want to contribute?</strong> See our <a href="https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#contributing">Contributing Guide</a>.</p>
<p><strong>Found a security issue?</strong> Please review our <a href="https://claude.ai/chat/SECURITY.md">Security Policy</a>.</p></body></html># Welcome to the VigileGuard Wiki! 🛡️

VigileGuard is a comprehensive Linux security audit tool designed to help system administrators and security professionals identify potential vulnerabilities and security misconfigurations in Linux environments.

## 📚 Quick Navigation

- [[🚀 Getting Started](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#getting-started)](#getting-started)
- [[📦 Installation](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#installation)](#installation)  
- [[🔧 Usage Guide](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#usage-guide)](#usage-guide)
- [[🐳 Docker Usage](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#docker-usage)](#docker-usage)
- [[⚙️ Configuration](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#configuration)](#configuration)
- [[🔍 Security Checks](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#security-checks)](#security-checks)
- [[📊 Output Formats](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#output-formats)](#output-formats)
- [[🛠️ CI/CD Integration](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#cicd-integration)](#cicd-integration)
- [[🤝 Contributing](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#contributing)](#contributing)
- [[🆘 Troubleshooting](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#troubleshooting)](#troubleshooting)

---

## 🚀 Getting Started

VigileGuard performs automated security audits of Linux systems, checking for:
- File permission vulnerabilities
- User account security issues
- SSH configuration problems
- System information gathering
- And much more!

### Quick Start
```bash
# Install VigileGuard
pip install vigileguard-security

# Run a basic security scan
vigileguard

# Generate a detailed JSON report
vigileguard --format json --output security-report.json
```

---

## 📦 Installation

### Method 1: PyPI Installation (Recommended)
```bash
pip install vigileguard-security
```

### Method 2: From Source
```bash
git clone https://github.com/navinnm/VigileGuard.git
cd VigileGuard
pip install -r requirements.txt
python vigileguard.py --help
```

### Method 3: Docker
```bash
docker pull vigileguard:latest
docker run --rm vigileguard:latest --help
```

### Method 4: Install Script
```bash
curl -sSL https://raw.githubusercontent.com/navinnm/VigileGuard/main/install.sh | bash
```

### Requirements
- **Python**: 3.8 or higher
- **Operating System**: Linux (Ubuntu, Debian, CentOS, RHEL, etc.)
- **Privileges**: Some checks require elevated privileges

---

## 🔧 Usage Guide

### Basic Commands

```bash
# Display help
vigileguard --help

# Show version
vigileguard --version

# Basic security scan (console output)
vigileguard

# Scan with JSON output
vigileguard --format json

# Save report to file
vigileguard --format json --output /path/to/report.json

# Use custom configuration
vigileguard --config /path/to/custom-config.yaml

# Enable debug output
vigileguard --debug
```

### Command Line Options

| Option | Description | Example |
|--------|-------------|---------|
| `--help` | Show help message | `vigileguard --help` |
| `--version` | Show version info | `vigileguard --version` |
| `--config`, `-c` | Custom config file | `vigileguard -c config.yaml` |
| `--output`, `-o` | Output file path | `vigileguard -o report.json` |
| `--format`, `-f` | Output format | `vigileguard -f json` |
| `--debug` | Enable debug mode | `vigileguard --debug` |

### Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success, no critical issues found |
| `1` | Critical or high-severity issues found |
| `130` | Interrupted by user (Ctrl+C) |
| `1` | General error |

---

## 🐳 Docker Usage

### Basic Docker Commands

```bash
# Run basic scan
docker run --rm vigileguard:latest

# Scan host filesystem (read-only)
docker run --rm -v /:/host:ro vigileguard:latest

# Save report to host
docker run --rm \
  -v $(pwd)/reports:/output \
  vigileguard:latest \
  --format json --output /output/scan-report.json

# Interactive mode
docker run --rm -it vigileguard:latest /bin/bash
```

### Secure Docker Usage

```bash
# Most secure configuration
docker run --rm \
  --read-only \
  --cap-drop=ALL \
  --cap-add=DAC_OVERRIDE \
  --security-opt=no-new-privileges:true \
  --user $(id -u):$(id -g) \
  -v /:/host:ro \
  -v $(pwd)/reports:/output \
  vigileguard:latest \
  --format json --output /output/security-audit.json
```

### Docker Compose

```yaml
version: '3.8'
services:
  vigileguard:
    image: vigileguard:latest
    read_only: true
    cap_drop:
      - ALL
    cap_add:
      - DAC_OVERRIDE
    security_opt:
      - no-new-privileges:true
    user: "1000:1000"
    volumes:
      - /:/host:ro
      - ./reports:/output
    command: --format json --output /output/daily-scan.json
```

---

## ⚙️ Configuration

### Default Configuration File

VigileGuard uses `config.yaml` for configuration:

```yaml
# VigileGuard Configuration
output_format: "console"          # console, json
severity_filter: "INFO"           # CRITICAL, HIGH, MEDIUM, LOW, INFO
excluded_checks: []               # List of checks to skip
custom_rules: {}                  # Custom security rules

# Scan Settings
scan_settings:
  enable_file_permissions: true
  enable_user_accounts: true
  enable_ssh_config: true
  enable_system_info: true
  
# Output Settings
output_settings:
  show_recommendations: true
  include_system_info: true
  max_findings_per_category: 50
  
# Thresholds
thresholds:
  max_world_writable_files: 10
  max_suid_sgid_files: 20
  password_min_length: 8
```

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `VIGILEGUARD_CONFIG` | Config file path | `./config.yaml` |
| `VIGILEGUARD_DEBUG` | Enable debug mode | `false` |
| `VIGILEGUARD_OUTPUT_DIR` | Default output directory | `./` |

### Custom Rules

```yaml
custom_rules:
  file_permissions:
    suspicious_executables:
      - "/tmp/*"
      - "/var/tmp/*"
    
  user_accounts:
    allowed_shells:
      - "/bin/bash"
      - "/bin/sh"
      - "/bin/zsh"
    
  ssh_config:
    required_settings:
      PermitRootLogin: "no"
      PasswordAuthentication: "no"
```

---

## 🔍 Security Checks

### File Permission Checks
- **World-writable files**: Identifies files writable by everyone
- **SUID/SGID binaries**: Finds potentially dangerous elevated privilege files
- **Sensitive file permissions**: Checks `/etc/passwd`, `/etc/shadow`, etc.
- **Home directory permissions**: Validates user home directory security

### User Account Checks
- **Empty passwords**: Identifies accounts without passwords
- **Duplicate UIDs**: Finds users with identical user IDs
- **Sudo configuration**: Checks for overly permissive sudo rules
- **Password policies**: Validates password strength requirements

### SSH Configuration Checks
- **Root login**: Checks if root SSH access is disabled
- **Password authentication**: Validates key-based authentication
- **Protocol version**: Ensures only SSH v2 is used
- **Host key permissions**: Verifies SSH host key security

### System Information Checks
- **OS version**: Identifies end-of-life operating systems
- **Kernel version**: Checks for outdated kernels
- **Running services**: Detects potentially risky services
- **Network configuration**: Reviews network security settings

---

## 📊 Output Formats

### Console Output
```bash
vigileguard --format console
```
- Rich, colorized terminal output
- Real-time progress indicators
- Severity-based color coding
- Detailed recommendations

### JSON Output
```bash
vigileguard --format json --output report.json
```
```json
{
  "scan_info": {
    "timestamp": "2025-06-11T10:30:00Z",
    "tool": "VigileGuard",
    "version": "1.0.3",
    "hostname": "server01"
  },
  "summary": {
    "total_findings": 15,
    "by_severity": {
      "CRITICAL": 2,
      "HIGH": 5,
      "MEDIUM": 6,
      "LOW": 2
    }
  },
  "findings": [
    {
      "category": "File Permissions",
      "severity": "HIGH",
      "title": "World-writable files found",
      "description": "Found 3 world-writable files in system directories",
      "recommendation": "Remove world-write permissions: chmod o-w <filename>",
      "details": {
        "files": ["/tmp/test.txt", "/var/log/app.log"]
      }
    }
  ]
}
```

---

## 🛠️ CI/CD Integration

### GitHub Actions

```yaml
name: Security Audit
on: [push, pull_request, schedule]

jobs:
  security-audit:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    
    - name: Run VigileGuard Security Audit
      run: |
        pip install vigileguard-security
        vigileguard --format json --output security-report.json
        
    - name: Upload Security Report
      uses: actions/upload-artifact@v4
      with:
        name: security-report
        path: security-report.json
```

### Jenkins Pipeline

```groovy
pipeline {
    agent any
    stages {
        stage('Security Audit') {
            steps {
                sh 'pip install vigileguard-security'
                sh 'vigileguard --format json --output security-report.json'
                archiveArtifacts artifacts: 'security-report.json'
            }
        }
    }
}
```

### GitLab CI

```yaml
security_audit:
  stage: test
  script:
    - pip install vigileguard-security
    - vigileguard --format json --output security-report.json
  artifacts:
    reports:
      junit: security-report.json
    paths:
      - security-report.json
```

---

## 🤝 Contributing

### Development Setup

```bash
# Clone the repository
git clone https://github.com/navinnm/VigileGuard.git
cd VigileGuard

# Create virtual environment
python -m venv venv
source venv/bin/activate

# Install development dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Run tests
pytest tests/

# Run linting
black vigileguard.py
flake8 vigileguard.py
mypy vigileguard.py
```

### Adding New Security Checks

1. **Create a new checker class**:
```python
class MySecurityChecker(SecurityChecker):
    def check(self) -> List[Finding]:
        # Implement your security logic
        pass
```

2. **Add to the audit engine**:
```python
self.checkers.append(MySecurityChecker())
```

3. **Write tests**:
```python
def test_my_security_checker():
    checker = MySecurityChecker()
    findings = checker.check()
    assert len(findings) >= 0
```

### Pull Request Guidelines

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass
5. Update documentation
6. Submit pull request

---

## 🆘 Troubleshooting

### Common Issues

#### Permission Denied Errors
```bash
# Run with sudo for privileged checks
sudo vigileguard

# Or use Docker with host access
docker run --rm --privileged -v /:/host:ro vigileguard:latest
```

#### Missing Dependencies
```bash
# Install missing Python packages
pip install -r requirements.txt

# Install system dependencies
sudo apt-get update
sudo apt-get install python3-dev
```

#### Configuration Errors
```bash
# Validate configuration file
python -c "import yaml; yaml.safe_load(open('config.yaml'))"

# Use default configuration
vigileguard --config /dev/null
```

#### Docker Issues
```bash
# Check Docker daemon
docker version

# Rebuild image
docker build --no-cache -t vigileguard:latest .

# Check container logs
docker logs <container_id>
```

### Debug Mode

```bash
# Enable debug output
vigileguard --debug

# Check specific components
VIGILEGUARD_DEBUG=1 vigileguard --format console
```

### Log Analysis

```bash
# Check system logs
sudo journalctl -u vigileguard

# Monitor real-time logs
tail -f /var/log/vigileguard.log
```

---

## 📖 Additional Resources

### Documentation
- [[Security Best Practices](https://claude.ai/chat/Security-Best-Practices)](Security-Best-Practices)
- [[Advanced Configuration](https://claude.ai/chat/Advanced-Configuration)](Advanced-Configuration)
- [[Custom Rules Guide](https://claude.ai/chat/Custom-Rules)](Custom-Rules)
- [[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)

### Community
- [[GitHub Discussions](https://github.com/navinnm/VigileGuard/discussions)](https://github.com/navinnm/VigileGuard/discussions)
- [[Issue Tracker](https://github.com/navinnm/VigileGuard/issues)](https://github.com/navinnm/VigileGuard/issues)
- [[Security Policy](https://github.com/navinnm/VigileGuard/blob/main/SECURITY.md)](https://github.com/navinnm/VigileGuard/blob/main/SECURITY.md)

### Examples
- [[Example Reports](https://claude.ai/chat/Examples/Reports)](Examples/Reports)
- [[Configuration Templates](https://claude.ai/chat/Examples/Configs)](Examples/Configs)
- [[CI/CD Templates](https://claude.ai/chat/Examples/CICD)](Examples/CICD)

---

## 📄 License

VigileGuard is released under the [[MIT License](https://github.com/navinnm/VigileGuard/blob/main/LICENSE)](https://github.com/navinnm/VigileGuard/blob/main/LICENSE).

---

## 🙏 Acknowledgments

- Security research community
- Open source contributors
- Linux security best practices guides
- OWASP security guidelines

---

**Need help?** Check our [[Troubleshooting Guide](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#troubleshooting)](#troubleshooting) or [[open an issue](https://github.com/navinnm/VigileGuard/issues)](https://github.com/navinnm/VigileGuard/issues).

**Want to contribute?** See our [[Contributing Guide](https://claude.ai/chat/253ec115-59b9-4637-ab25-63509d2b1c17#contributing)](#contributing).

**Found a security issue?** Please review our [[Security Policy](https://claude.ai/chat/SECURITY.md)](SECURITY.md).
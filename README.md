# OSINT Framework

Modular intelligence gathering platform for automated reconnaissance and OSINT operations.

## Features

- **Modular Architecture** - Pluggable modules for DNS, WHOIS, HTTP/SSL, subdomain enumeration, port scanning, and more
- **Async Execution** - High-performance concurrent scanning with configurable rate limiting
- **Multiple Output Formats** - JSON, CSV, HTML reports
- **Configurable** - YAML configuration files, CLI overrides
- **Extensible** - Simple module interface for custom intelligence sources

## Installation

```bash
pip install osint-framework
```

Or from source:

```bash
git clone https://github.com/username/osint-framework
cd osint-framework
pip install -e .
```

## Quick Start

```bash
# Basic domain reconnaissance
osint example.com

# Multiple targets with specific modules
osint example.com test.com -m dns_recon whois http_ssl

# Using config file
osint -c config.yaml example.com

# Export as HTML report
osint example.com -f html -o ./reports
```

## Configuration

Create a `config.yaml`:

```yaml
modules:
  - dns_recon
  - whois
  - http_ssl
  - subdomain_enum
  - port_scan
exclude: []
timeout: 300
rate_limit: 10
recursive: false
depth: 2
output_format: json
output_path: ./results
api_keys:
  shodan: "your-key"
  censys: "your-id:your-secret"
  virustotal: "your-key"
```

## Modules

| Module | Description | Target Types |
|--------|-------------|--------------|
| `dns_recon` | DNS record enumeration (A, AAAA, MX, NS, TXT, SOA, CNAME, CAA, PTR) | domain |
| `whois` | Domain registration data, expiry monitoring | domain |
| `http_ssl` | HTTP headers, SSL certificates, technology fingerprinting | domain, url, ip |
| `subdomain_enum` | Subdomain discovery via multiple sources | domain |
| `port_scan` | TCP port scanning with service detection | ip, cidr |
| `email_harvest` | Email address discovery from public sources | domain |
| `cert_transparency` | Certificate Transparency log monitoring | domain |
| `threat_intel` | IP/domain reputation via threat feeds | ip, domain |

## Architecture

```
osint-framework/
├── src/osint_framework/
│   ├── core/
│   │   ├── engine.py       # Main orchestration
│   │   ├── models.py       # Data models
│   │   ├── modules.py      # Module registry
│   │   └── output.py       # Reporting & export
│   ├── modules/            # Built-in modules
│   └── cli.py              # Command interface
├── tests/
├── docs/
└── pyproject.toml
```

## Development

```bash
# Install dev dependencies
pip install -e ".[dev]"

# Run tests
pytest

# Lint
ruff check .
ruff format .

# Type check
mypy src/
```

## License

MIT License - see LICENSE file for details.
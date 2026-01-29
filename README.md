# curl to sqlmap

A simple web-based tool that converts curl commands to sqlmap commands for SQL injection testing.

## Features

- Real-time conversion as you type
- Parses curl commands including URLs, headers, cookies, and POST data
- Configurable sqlmap options organized by category:
  - **Request**: Random User-Agent, Tor, proxy settings
  - **Detection**: Level, risk, DBMS, technique
  - **Injection**: Target parameter, randomize values
  - **Enumeration**: Databases, tables, columns, dump
  - **General**: Batch mode, verbosity, flush session
  - **OS Access**: OS shell, OS pwn
- One-click copy to clipboard
- No server required - runs entirely in the browser

## Usage

1. Paste your curl command in the input field
2. Configure sqlmap options as needed
3. Copy the generated sqlmap command

## Disclaimer

**This tool is provided for educational and authorized security testing purposes only.**

- Only use sqlmap and this tool against systems you own or have explicit written permission to test
- Unauthorized access to computer systems is illegal in most jurisdictions
- The authors of this tool are not responsible for any misuse or damage caused by this tool
- Always follow responsible disclosure practices when discovering vulnerabilities
- Ensure compliance with all applicable laws and regulations before conducting security testing

By using this tool, you agree to use it responsibly and legally.

## License

MIT

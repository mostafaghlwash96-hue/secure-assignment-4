# Secure Software Development - Assignment 04

## Student Information
- **Name:** Mostafa Ghalwash
- **Student ID:** 2305180
- **Course:** Secure Software Development
- **Assignment:** 04

## Project Overview

This project implements security vulnerability detection using Semgrep static analysis tool. The project focuses on detecting two critical web application vulnerabilities:

1. **Command Injection** - Detecting unsafe shell command execution
2. **Cross-Site Scripting (XSS)** - Detecting unencoded output that could lead to XSS attacks

## Project Structure

```
├── semgrep-rules/
│   ├── command-injection.yaml      # Rule for detecting command injection vulnerabilities
│   ├── xss-detection.yaml          # Rule for detecting direct output without encoding
│   ├── xss-detection2.yaml         # Rule for detecting user input output without encoding
│   └── xss-detection3.yaml         # Rule for detecting variable output without encoding
├── scan-results/
│   ├── command-injection-results.txt   # Detailed results for command injection scans
│   ├── xss-results.txt                 # Detailed results for XSS scans
│   └── summary.txt                     # Summary of all vulnerabilities found
└── README.md                           # This file
```

## Semgrep Rules

### Command Injection Detection (`command-injection.yaml`)
- **Purpose:** Detects potential command injection vulnerabilities
- **Pattern:** Identifies `shell_exec()` function calls that may contain user input
- **Severity:** ERROR
- **Language:** PHP

### XSS Detection Rules

#### 1. Direct Output (`xss-detection.yaml`)
- **Purpose:** Detects direct output without encoding
- **Pattern:** Identifies `echo` statements that may output unencoded data
- **Severity:** ERROR
- **Language:** PHP

#### 2. User Input Output (`xss-detection2.yaml`)
- **Purpose:** Detects output of user input (e.g., `$_GET`) without encoding
- **Pattern:** Identifies `echo $_GET[...]` statements
- **Severity:** ERROR
- **Language:** PHP

#### 3. Variable Output (`xss-detection3.yaml`)
- **Purpose:** Detects output of variables without encoding
- **Pattern:** Identifies `echo $...` statements
- **Severity:** ERROR
- **Language:** PHP

## Scan Results Summary

According to the scan results:

- **Total Vulnerabilities Found:** 870
  - **Command Injection:** 14 vulnerabilities
  - **XSS:** 859 vulnerabilities

### Command Injection Findings

The scan identified 14 instances of potential command injection vulnerabilities across multiple PHP files, including:
- `content-security-policy.php`
- `database-offline.php`
- `dns-lookup.php`
- `echo.php`
- `test-connectivity.php`
- Various web service files (REST and SOAP)

### XSS Findings

The scan identified 859 instances of potential XSS vulnerabilities across numerous PHP files, including:
- Direct output without encoding
- User input output without proper sanitization
- Variable output without encoding

## Installation

### Prerequisites
- Python 3.6 or higher
- Semgrep CLI tool

### Installing Semgrep

```bash
# Using pip
pip install semgrep

# Or using Homebrew (macOS)
brew install semgrep

# Or using Docker
docker pull returntocorp/semgrep
```

## Usage

### Running Command Injection Scan

```bash
semgrep --config=semgrep-rules/command-injection.yaml --json -o scan-results/command-injection-results.txt <target-directory>
```

### Running XSS Scan

```bash
# Scan with all XSS detection rules
semgrep --config=semgrep-rules/xss-detection.yaml --config=semgrep-rules/xss-detection2.yaml --config=semgrep-rules/xss-detection3.yaml --json -o scan-results/xss-results.txt <target-directory>
```

### Running All Scans

```bash
# Scan for both command injection and XSS
semgrep --config=semgrep-rules/ --json -o scan-results/all-results.txt <target-directory>
```

## Example Output

The scan results show:
- File paths where vulnerabilities were found
- Line numbers of vulnerable code
- Code snippets showing the vulnerable pattern
- Severity level (ERROR)

## Security Recommendations

### For Command Injection:
1. **Avoid `shell_exec()`** - Use safer alternatives like PHP's built-in functions
2. **Input Validation** - Always validate and sanitize user input before using it in shell commands
3. **Use Parameterized Commands** - If shell execution is necessary, use parameterized commands or escape functions
4. **Whitelist Input** - Only allow specific, expected values

### For XSS:
1. **Output Encoding** - Always encode output using functions like `htmlspecialchars()` or `htmlentities()`
2. **Content Security Policy (CSP)** - Implement CSP headers to mitigate XSS attacks
3. **Input Validation** - Validate and sanitize all user input
4. **Use Template Engines** - Modern template engines automatically escape output

## Technologies Used

- **Semgrep** - Static analysis tool for finding bugs and vulnerabilities
- **YAML** - Rule definition format
- **PHP** - Target language for vulnerability detection

## References

- [Semgrep Documentation](https://semgrep.dev/docs/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Command Injection](https://owasp.org/www-community/attacks/Command_Injection)
- [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

## License

This project is created for educational purposes as part of the Secure Software Development course.

---

**Note:** This project was developed for educational purposes to demonstrate static analysis techniques for security vulnerability detection.



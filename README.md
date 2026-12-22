# ASTRA-XDR

**ASTRA-XDR** is an intentionally vulnerable Employee Management Application designed for security testing, vulnerability research, and educational purposes in security operations and DevSecOps practices.

> ⚠️ **WARNING**: This application contains deliberate security vulnerabilities. It is designed ONLY for learning and testing in controlled environments. Do NOT deploy to production. Do NOT use with real sensitive data.

## 🎯 Project Overview

ASTRA-XDR demonstrates common OWASP vulnerabilities and security misconfigurations through a realistic Flask-based web application. It serves as a practical learning platform for:

- Security researchers and penetration testers
- DevSecOps professionals learning threat detection
- Developers understanding real-world vulnerabilities
- Students studying application security

The application features:

- ✅ Employee management dashboard
- ✅ User authentication system (with SQL injection vulnerabilities)
- ✅ REST API endpoints
- ✅ File upload functionality
- ✅ Database operations
- ✅ Containerized deployment (Docker & Kubernetes)
- ✅ Integrated security scanning (Trivy, SonarCloud)

## 🔴 Known Vulnerabilities

ASTRA-XDR intentionally includes the following OWASP Top 10 vulnerabilities:

| # | Vulnerability | Location |
|---|---|---|
| 1 | Hardcoded Secret Key | `app.secret_key` |
| 2 | Hardcoded Credentials | `ADMIN_CREDENTIALS` dictionary |
| 3 | Weak Authentication | Login validation logic |
| 4 | SQL Injection | `/login` and `/search` endpoints |
| 5 | No Rate Limiting | Authentication endpoints |
| 6 | Insecure Direct Object Reference (IDOR) | `/api/employees/<id>` |
| 7 | Sensitive Data Exposure | API responses expose PII/SSN |
| 8 | Reflected XSS | `/search` endpoint |
| 9 | File Upload Vulnerabilities | Dangerous file types allowed (exe, sh) |
| 10 | Debug Mode Enabled | Production debug mode active |

## 📋 Prerequisites

- Python 3.8+
- pip or conda
- Docker & Docker Compose (optional, for containerized deployment)
- Kubernetes cluster (optional, for K8s deployment)

## 🚀 Quick Start

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ASTRA-XDR.git
   cd ASTRA-XDR
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Access the application**
   ```
   http://localhost:5000
   ```

5. **Login with demo credentials**
   ```
   Username: admin
   Password: admin123
   
   OR
   
   Username: manager
   Password: manager123
   
   OR
   
   Username: user
   Password: user123
   ```

### Using Docker

1. **Build the Docker image**
   ```bash
   docker build -t astra-xdr:latest .
   ```

2. **Run the container**
   ```bash
   docker run -p 5000:5000 astra-xdr:latest
   ```

### Kubernetes Deployment

1. **Deploy to Kubernetes**
   ```bash
   kubectl apply -f deployment.yaml
   kubectl apply -f rbac.yaml
   ```

2. **Verify deployment**
   ```bash
   kubectl get pods
   kubectl port-forward <pod-name> 5000:5000
   ```

## 📁 Project Structure

```
ASTRA-XDR/
├── app.py                      # Main Flask application
├── dashboard_app.py            # Dashboard module
├── requirements.txt            # Python dependencies
├── Dockerfile                  # Docker configuration for app
├── Dockerfile.dashboard        # Docker configuration for dashboard
├── deployment.yaml             # Kubernetes deployment manifest
├── dashboard-deployment.yaml   # Dashboard K8s manifest
├── rbac.yaml                   # Kubernetes RBAC configuration
├── sonar-project.properties    # SonarCloud configuration
├── scripts/
│   └── ai_remediation.py       # Remediation automation script
├── k8s/
│   └── employee-app.yaml       # Additional K8s configurations
├── tests/
│   └── test_app.py             # Unit tests with pytest
└── trivy-results.json          # Container vulnerability scan results
```

## 🔬 Testing & Scanning

### Unit Tests

Run the test suite:

```bash
pytest tests/ -v
pytest tests/ --cov=. --cov-report=html
```

### Container Scanning (Trivy)

Scan the Docker image for vulnerabilities:

```bash
trivy image astra-xdr:latest
python test_trivy.py
```

### Code Quality (SonarCloud)

SonarCloud analysis is configured in `sonar-project.properties`. Results help identify code quality issues and security hotspots.

## 🎓 Learning Objectives

Use ASTRA-XDR to understand:

- **SQL Injection**: Exploit database queries through unsanitized inputs
- **Cross-Site Scripting (XSS)**: Inject malicious scripts via search functionality
- **Authentication Bypass**: Exploit weak authentication mechanisms
- **IDOR Vulnerabilities**: Access unauthorized resources via direct object references
- **Sensitive Data Exposure**: Retrieve exposed PII and credentials
- **File Upload Attacks**: Upload and execute dangerous file types
- **Configuration Issues**: Identify hardcoded secrets and insecure settings
- **Container Security**: Analyze vulnerabilities in Docker images
- **DevSecOps Practices**: Implement security scanning in CI/CD pipelines

## 🛡️ Security Testing Guide

### Example: Testing SQL Injection

1. Navigate to login page: `http://localhost:5000/login`
2. In username field, enter: `admin' OR '1'='1`
3. Enter any password
4. Observe authentication bypass

### Example: Testing XSS

1. Navigate to search: `http://localhost:5000/search?q=<script>alert('XSS')</script>`
2. Observe JavaScript execution in the page

### Example: Testing IDOR

1. Login as any user
2. Access API: `http://localhost:5000/api/employees/101`
3. Observe sensitive employee data exposed

## 📊 Features

| Feature | Status | Purpose |
|---------|--------|---------|
| Employee Management | ✅ Active | CRUD operations on employee data |
| Authentication | ✅ Active | User login (SQL Injection vulnerable) |
| Dashboard | ✅ Active | Analytics and reporting interface |
| API Endpoints | ✅ Active | RESTful operations (IDOR vulnerable) |
| File Upload | ✅ Active | Document upload (type validation bypass) |
| Database | ✅ Active | SQLite employee records |
| CSRF Protection | ✅ Active | Token-based CSRF mitigation |
| Search Functionality | ✅ Active | Employee search (XSS + SQLi vulnerable) |

## 🔄 API Endpoints

### Authentication
- `GET/POST /login` - User login
- `GET /logout` - User logout

### Employees
- `GET /api/employees` - List all employees
- `POST /api/employees` - Create new employee
- `GET /api/employees/<id>` - Get employee details (IDOR)
- `DELETE /api/employees/<id>` - Delete employee

### Search
- `GET /search?q=<query>` - Search employees (XSS + SQLi)

### Upload
- `POST /upload` - Upload file (type validation bypass)

## 🚨 Disclaimer

- This application is designed for educational and authorized security testing ONLY
- Unauthorized testing against systems you do not own is illegal
- Use only in isolated lab environments
- Do not store real sensitive data
- Always obtain proper authorization before testing
- The maintainers are not responsible for misuse

## 🤝 Contributing

Contributions are welcome! Please consider:

- Adding new vulnerability scenarios
- Improving documentation
- Enhancing testing capabilities
- Fixing accidental production-quality code (not intentional vulnerabilities)
- Improving deployment configurations

## 📝 License

This project is released under the MIT License. See [LICENSE](LICENSE) file for details.

## 🔗 Related Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP WebGoat](https://owasp.org/www-project-webgoat/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [Flask Security Best Practices](https://flask.palletsprojects.com/en/2.3.x/security/)
- [Trivy Security Scanner](https://github.com/aquasecurity/trivy)

## 📧 Contact & Support

For questions, issues, or feedback:
- Open an issue on GitHub
- Create a pull request with improvements
- Check existing issues before reporting duplicates

## ⭐ Acknowledgments

ASTRA-XDR is inspired by security research applications and designed to bridge the gap between theoretical security knowledge and practical vulnerability assessment skills.

---

**Remember**: The goal of ASTRA-XDR is to learn and improve security practices. Use this knowledge responsibly and ethically! 🛡️

STATIC APPLICATION SECURITY TESTING (SAST) FOLDER

This assignment uses Semgrep Community Edition as an example. The required scan log must be created by scanning the actual project. Do not create a fabricated log.

Install Semgrep (Python 3 required):
  python3 -m pip install semgrep

From the repository root:
  mkdir -p SAST
  semgrep scan --config auto . > "SAST/Udawaththa_Dissanayakage_Gayantha_Chamith_Madhubhashana.txt" 2>&1

Review each finding for validity, severity, and remediation before committing the log. A scan with zero findings is not proof that the project has no vulnerabilities.

Semgrep documentation: https://docs.semgrep.dev/customize-semgrep-ce

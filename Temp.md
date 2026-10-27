
## SonarQube

SonarQube is an open-source platform developed by SonarSource for continuous inspection of code quality. It acts as an automated "spell checker" for code, performing Static Application Security Testing (SAST) and analysis across 30+ programming languages (such as Java, Python, JavaScript, C#, C++, Go, and SQL).

**What Does SonarQube Look For?**
SonarQube analyzes source code without executing it and categorizes issues into three main areas:
* Bugs: Coding errors that cause unexpected behavior or runtime crashes (e.g., null pointer dereferences, resource leaks).
* Vulnerabilities & Security Hotspots: Weaknesses that could be exploited by attackers (e.g., SQL injection, hardcoded credentials, weak encryption).
* Code Smells: Maintainability issues that make code difficult to read, modify, or extend (e.g., duplicated blocks, overly complex functions, unused variables).
It also measures structural health metrics like unit test coverage percentage, duplicated code density, and overall technical debt (the estimated time required to fix all current issues).

.github\workflows\sonarqube.yml

```yml
name: SonarQube Scan

on:
  push:
    branches:
      - develop
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  sonarqube-scan:
    permissions:
      contents: read
      pull-requests: write
    name: SonarQube Scan
    runs-on:
      group: small-runners
    steps:
      - uses: actions/checkout@...6410c181273ba90b1 #v7.0.1
        with:
          fetch-depth: 0  # Shallow clones should be disabled for a better relevancy of analysis
      - uses: SonarSource/sonarqube-scan-action@...07dac145c9d6ae9 #v8.3.0
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
          SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
```

Configuration Overview
* Triggers (on): Runs on pushes to develop and on open, updated (synchronize), or reopened pull requests.
* Runner (runs-on): Executes on the self-hosted small-runners group.
* Permissions: Requires contents: read to check out code and pull-requests: write to publish PR decoration comments.
* Execution: Fetches full git history (fetch-depth: 0) and runs the SonarSource/sonarqube-scan-action action using repository secrets for authentication.










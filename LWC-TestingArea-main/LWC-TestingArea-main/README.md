Salesforce LWC Development Environment with Codespaces
This repository provides a ready-to-use template for developing Salesforce Lightning Web Components (LWC) in a GitHub Codespace.

How to Use This Template
1. Create Your Repository
- Click the "Use this template" button on GitHub to create your own repository from this template.

2. Launch Codespace
- Once your repository is created, click the "Code" button and select "Create a new codespace".
- GitHub will build your cloud-based development environment. This may take a few minutes the first time.

Environment Setup
Before you begin development, complete the following setup steps:

1. Install Java 21
- Ensure Java v21 is installed on your system.
- Confirm that the JAVA_HOME environment variable is set correctly and points to the JDK installation directory.

2. Install Salesforce Code Analyzer
- Open the integrated terminal in VS Code and run:
    sf plugins install code-analyzer

3. Add Apex PMD Extension
- Install the Apex PMD extension from the VS Code Marketplace to enable static code analysis.

Reference: https://trailhead.salesforce.com/content/learn/projects/set-up-your-lightning-web-components-developer-tools/install-development-tools

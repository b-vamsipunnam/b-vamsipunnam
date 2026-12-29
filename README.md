# Hi, I'm Vamsi

**Lead SDET | Enterprise Automation Engineer | [Robot Framework Ambassador](https://robotframework.org/ambassador/) | [IEEE Senior Member](https://ieeexplore.ieee.org/author/284326241401353)**

I'm Bhimeswara Vamsi Punnam, a Lead Software Development Engineer
in Test with 12+ years of experience building automation frameworks,
developing reusable tools and leading quality engineering teams.

I work primarily with Python, Java, Selenium and Robot Framework.
My interests include browser automation, parallel execution,
API integration and AI-assisted software development.

I maintain two open-source Salesforce tools and contribute to
Robot Framework's SeleniumLibrary. I focus on making long-running
automation workflows easier to validate, troubleshoot and recover.

## Projects I maintain

### [Salesforce Files Bulk Downloader](https://github.com/b-vamsipunnam/salesforce-files-downloader-tool)

An open-source tool for extracting Salesforce files and associated
metadata for migration, backup and archival activities.

It combines REST API metadata retrieval with authenticated browser
downloads, parallel batch processing, file validation and bounded
retries.

In a published benchmark involving **10,000 files totaling 6.4 GB**,
execution time decreased from **240 minutes with one worker to
31 minutes with eight workers**, achieving a **7.74× speedup**.

[Getting started](https://github.com/b-vamsipunnam/salesforce-files-downloader-tool/blob/main/docs/Installation.md)

### [Salesforce Objects Scanner](https://github.com/b-vamsipunnam/salesforce-objects-scanner-tool)

An open-source tool that helps teams assess Salesforce data volumes
before migration, archival and cleanup activities.

It supports parallel scanning across Salesforce Data and Tooling APIs.
Excel and JSON reports distinguish successful record counts, skipped
objects and operational failures.

I evaluated the scanner across **2,409 Salesforce objects** using
different worker configurations to study execution performance,
scalability and query restrictions.

[Getting started](https://github.com/b-vamsipunnam/salesforce-objects-scanner-tool/blob/main/docs/installation.md)

## Contributions to SeleniumLibrary

I contribute new features, bug fixes and automated tests to
[Robot Framework's SeleniumLibrary](https://github.com/robotframework/SeleniumLibrary)
in collaboration with project maintainers.

### New keywords

Both keywords were released in
[SeleniumLibrary 6.9.0](https://github.com/robotframework/SeleniumLibrary/releases/tag/v6.9.0).

- [**Get CSS Property Value**](https://github.com/robotframework/SeleniumLibrary/pull/1969)
  retrieves an element's computed CSS property value.

- [**Drag And Drop Across Frames**](https://github.com/robotframework/SeleniumLibrary/pull/1953)
  enables drag-and-drop operations between elements in different
  browser frames.

### Bug fixes and test improvements

Both fixes were released in
[SeleniumLibrary 6.10.0](https://github.com/robotframework/SeleniumLibrary/releases/tag/v6.10.0).

- [**Table footer validation**](https://github.com/robotframework/SeleniumLibrary/pull/2000)
  improved table footer matching to recognize both `<th>` and `<td>`
  cells, with additional regression tests.

- [**Headless Chrome test reliability**](https://github.com/robotframework/SeleniumLibrary/pull/2001)
  resolved cross-frame drag-and-drop acceptance test failures by
  managing browser viewport dimensions and restoring the original
  window size after each test.

[View all merged contributions](https://github.com/robotframework/SeleniumLibrary/pulls?q=is%3Apr+author%3Ab-vamsipunnam+is%3Amerged)

## Research

**[A Single-Node Parallel Framework for Bulk Binary File Extraction from Salesforce CRM: Design and Performance Evaluation](https://ieeexplore.ieee.org/document/11627370)**

IEEE Cloud Summit 2026 | Washington, DC

I authored and presented this paper on the design and performance
of parallel Salesforce file extraction using Robot Framework and Pabot.

The study evaluates execution time, scalability and parallel efficiency
across different worker configurations on a single machine.

## Core technologies

| Area | Technologies |
|---|---|
| Programming | Python, Java, SQL |
| Test automation | Robot Framework, Selenium WebDriver, SeleniumLibrary, TestNG |
| API automation | REST APIs, REST Assured, RequestsLibrary |
| Parallel execution | Pabot |
| CI/CD and build tools | Jenkins, GitHub Actions, Maven |
| Salesforce | Salesforce CLI, SOQL, Data API, Tooling API, CumulusCI |
| Databases | Oracle, SQL Server |
| Cloud storage | Amazon S3 |
| AI-assisted development | GitHub Copilot, OpenAI Codex |

## Community

- **Robot Framework Ambassador**
- **IEEE Senior Member**
- **IEEE Senior Member Panel Reviewer**
- **IEEE Access Peer Reviewer**
- **IEEE Published Author**
- **IEEE Conference Speaker**
- **Robot Framework Americas Speaker**

## Connect

[LinkedIn](https://www.linkedin.com/in/bvamsipunnam/) ·
[IEEE Xplore](https://ieeexplore.ieee.org/author/284326241401353) ·
[ORCID](https://orcid.org/0009-0009-4668-0244)

I'm happy to exchange ideas about test automation, framework
development, Salesforce engineering, AI-assisted development
and open-source software.

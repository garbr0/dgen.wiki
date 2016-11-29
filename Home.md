# Goals
Kenobe's goal is to be a document automation system built for pentesters by pentesters.

Some ideas and intentions are to implement a system that facilitates:
* Collaboration between users working on a project.
* Allows for easy searching of previous documents
* Collection of statistics
* Reduce documentation time
* Improve consistency
* Provide change management and quality assurance functions
* Streamline collection and storage of test data/logs

# Design principals
* Use open source software
* Leverage existing technologies
* Maintain a module design to facilitate integration with a testers tools of choice
* Remain OS agnostic
* Provide an interface that will be comfortable to tech folk (i.e. text based, command line driven)
* Allow folk to focus on writing reports without worrying about formatting

# Requirements
## Findings
Findings (bugs) must include:
* Severity
* A description of the bug (i.e. impact summary)
* Steps for replication (i.e. exploitation)
* Recommendations

## Categories	
It must be possible to select categories for types of findings (e.g. XSS, SQLi, Command Injection…) which would pre-populate the recommendations with best practice answers (this is of huge value in ensuring consistency).

## Pre-population
It may also pre-populate:
* Severity, which is of less value as this might change depending on the impact from exploitation.
* Parts of description, would still need customization. Need to weigh up this against the potential for too much boilerplate.

## Reports
The system must have a way of grouping a series of bugs into a test/report, and allow us to write an exec summary and introduction (which could be partially pre-populated). A test should include the following data:
* Title
* Client
* Change history - can be done based on either report creation (see below), or as bugs are entered into the test.
* Exec summary
* Introduction
* List of findings (bugs)
* Optional appendices

## Category management	
The application must include a way to create, update and delete bug categories and their metadata.

## Search

The tool should have a search feature which allows us to search on any combination of the fields defined above.	

## Issue tracking	
The tool should allow for tracking issues post report to verify they’ve been fixed.

## Statistics collection
Allow for collecting statistics on clients, how many vulns per test, what types are common, how bad are they, do they get fixed.	

## Statistics reporting	
Statistics should be put into a spreadsheet and graphed to give annual reports on the effectiveness of security programs.

## Pretty printed test reports

There would need to be an output function to at pretty printed report supporting at least the PDF format, with HTML and word a preferred bonus.

## Report contents
The exec summary, introduction, findings and appendices must support some sort of simple markup language, that we can translate into the styles for pretty printed reports.

## Report formatting
Mark up fields must include:
* Document body: inc bold/italic text
* Paragraphs
* Unordered lists
* Ordered lists
* Code blocks
* URL links
* Images and captions
* Tables and captions
* Sections
* Cross references

## Change control
The tool must support some sort of change control, to allow for peer review, document history and record updates to a test.

## Tool integration	
The application must support saving of tool output for review later.

OPTIONAL: Import data from scanning tools:
Nessus
Nmap
Burp Suite Pro

## MFA	
Application should support MFA over remote connections.

## Credentials	
Application must support integration with existing authentication infrastructure (LDAP)

# Goals
Yarg (Yet Another Report Generator)'s goal is to be a document automation system built for pentesters by pentesters.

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
## Repositories
* The application must support multiple repositories for different users to facilitate collaboration
* A repository can be either:
  * Local repositories for each user
  * A master repository for a team
* Repositories should be able to communicate over a remote network connection
  * Centralised authentication should be supported for comms to master repos
* Authentication is required for remote network comms
* Users should be able to:
  * Push to a master repo 
  * Pull from another users local repo

## Documents
* The application should allow users to create a document from smaller, related fragments.
* Each fragment should have an arbitrary structure, consisting of headings, subheadings and the document elements described below.
* Each document should have an optional title, change history, and appendices
* It must be possible to specify the order of fragments when constructing a document
  * The default order will be alphabetical (ascending)
* Documents and fragments must support the use of arbitrarily named variables
* It should be possible to pre-populate a fragment using a template

## Search
The application should allow searching by:
* Document/fragment names and content
* Variables
* Templates names and content

## Pentest reports
### Structure
Pentest reports should have the following structure
* Title page
* Change history
  * Manual to start, but automatically generated based on change history later
* Exec summary - this can be partially prepopulated
* Introduction - this can be partially prepopulated
* Findings - this can be partially prepopulated
* Optional appendices - this can be partially prepopulated

### Findings
Findings (bugs) must include:
* Severity
* A description of the bug (i.e. impact summary)
* Steps for replication (i.e. exploitation)
* Recommendations

### Categories	
It must be possible to select categories for types of findings (e.g. XSS, SQLi, Command Injection…) which would pre-populate the recommendations with best practice answers (this is of huge value in ensuring consistency).

### Pre-population
It may also pre-populate:
* Severity, which is of less value as this might change depending on the impact from exploitation.
* Parts of description, would still need customization. Need to weigh up this against the potential for too much boilerplate.

### Category management	
The application must include a way to create, update and delete bug categories and their metadata.

### Issue tracking	
The tool should allow for tracking issues post report to verify they’ve been fixed.
* Todo at a later point in development.

## Statistics collection
The application should facilitate collecting user defined statistics into a database for reporting

## Document language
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

## Pretty printed test reports
There must be a function to produce a pretty printed report supporting at least the PDF format, with HTML and word a preferred bonus.

## Change control
The tool must support some sort of change control, to allow for peer review, document history and record updates to a test.

## Tool integration	
The application must support saving of tool output for review later.

OPTIONAL: Import data from scanning tools:
Nessus
Nmap
Burp Suite Pro


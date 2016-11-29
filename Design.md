# Design overview
* Git will be used as the filesystem and for version control
* * A master repo will house all information
* * Templates will be stored as a submodule in the master repo
* * Client data will be stored in their own submobules
* Markdown will be used for formatting
* Pandoc and wkhtmltopdf for pretty printed reports in HTML and PDF
* * config.yamls will be used to store statistical information for findings

# Interface

.
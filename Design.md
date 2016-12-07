# Design overview
* Git will be used as the filesystem and for version control
  * A master repo will house all information
  * Templates will be stored as a submodule in the master repo
  * Client data will be stored in their own submobules
* Markdown will be used for formatting
* Pandoc and wkhtmltopdf for pretty printed reports in HTML and PDF
  * config.yamls will be used to store statistical information for findings

# Interface
yarg will consist of the following commands:

## Initialise new
* repository as master
`yarg init master`
* repository as local
`yarg init local`
* project
`yarg init project [name]`

## Search features
* search projects for text and file-names
`yarg search text [text]`
* search projects for variable names and values
`yarg search var [text]`
* search templates for text and file-names
`yarg search template [text]`

## Working with repositories
* set mater repo
`yarg config master [repo]`
* commit files back to yarg, creating a new version for change history/document control (wildcard support)
`yarg commit [files]`
* pull project from another user (defaults to current dir)
`yarg pull [repo] [project]`
* push project to master repo (defaults to current dir)
`yarg push [project]`
* list projects in master repo
`yarg list`

## Report generation
* generate report in HTML
`yarg gen html [filename]`
* generate report in PDF
`yarg gen pdf [filename]`
* change HTML stylesheet for project (default to current dir)
`yarg style [stylesheet] [project]`
* change report template for project (default to current dir)
`yarg template [template] [project]`

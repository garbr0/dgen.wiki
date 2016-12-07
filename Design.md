# Design overview
* Git will be used as the filesystem and for version control
* * A master repo will house all information
* * Templates will be stored as a submodule in the master repo
* * Client data will be stored in their own submobules
* Markdown will be used for formatting
* Pandoc and wkhtmltopdf for pretty printed reports in HTML and PDF
* * config.yamls will be used to store statistical information for findings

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
* search for text and file-names
`yarg search text [text]`
* search for variable names and values
`yarg search var [text]`

## Working with repositories
* set mater repo
`yarg config master [repo]`
* clone project from remote repo (defaults to master)
`yarg clone [repo] [project]

## Working with documents
* commit files back to yarg (wildcard support)
`yarg commit [files]`
* pull project from another user
`yarg get `
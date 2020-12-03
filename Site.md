# Inspiration
https://docs.ghost.org/concepts/introduction/

# Site Generation
Instructions for running, editing, and publishing the www.slatekit.com site.
The site is developed using **[Hugo](http://www.gohugo.io)** with a mixture of markdown and html files.

# Local
```bash
# Assume local dir = ~/slatekit, download the gh-pages branch
git clone -b gh-pages git@github.com:code-helix/slatekit.git

# Move to dir
cd src/hugo/slatekit-v3

# Run hugo while serving drafts
hugo serve -D 

# Go to http://localhost:1313/

# Generate site
hugo
```

# Notes
1. layouts : page layouts - can reference partials 
2. partials : html sections
3. shortcodes: functions - to be used in markdown files


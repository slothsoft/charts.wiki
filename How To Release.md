The release was set up using [this guide](https://dzone.com/articles/publish-your-artifacts-to-maven-central).

# Pre-Release Steps

1. Check TODOs and FIXMEs: Create issues for the next milestone(s) or fix them
1. Update documentation 
    - run `clean verify -Pdoc -Dexamples-files-dir=../charts.wiki/` or the Eclipse launch config "Create Doc.launch"
    - commit code and wiki
    - check that wiki pages are not broken


# Release

    mvn clean
    mvn release:prepare
    mvn release:perform
    
    git push–tags
    git push origin master


# Post-Release Steps

1. <nothing yet>


# New Milestone

1. Plan milestone in the GitHub issues
1. Update README.md with the planned version
    - **Getting Started** > **Installing** - change Maven version
    - **Versions** - add new milestone / version here
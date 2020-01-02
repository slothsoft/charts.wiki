The release was set up using [this guide](https://dzone.com/articles/publish-your-artifacts-to-maven-central). It was committed for issue [#22 Make Releaseable](https://github.com/slothsoft/charts/issues/22).

# Pre-Release Steps

1. Check TODOs and FIXMEs: Create issues for the next milestone(s) or fix them
1. Update documentation 
    - run `clean verify -Pdoc -Dexamples-files-dir=../charts.wiki/` or the Eclipse launch config "Create Doc.launch"
    - commit code and wiki
    - check that wiki pages are not broken
1. Update README.md with the planned version
    - **Getting Started** > **Installing** - change Maven version
    - **Versions** - add new milestone / version here


# Release

(TODO: the release tag is still questioned)

    mvn clean release:prepare -DreleaseVersion=0.1.0 -DdevelopmentVersion=0.2.0-SNAPSHOT -DscmCommentPrefix="[#26] " -B
    mvn release:perform
    
    git push origin -–tags
    git push origin master


# Post-Release Steps

1. Check that the project got released to [Sonatype](https://oss.sonatype.org/)
2. Create a GitHub release from the freshly created tag; the description should be taken from the README.md
    - **Title:** v&lt;version>
    - **Description:** &lt;version description>: &#91;Issues](https://github.com/slothsoft/charts/milestone/x?closed=1)


# New Milestone

1. Plan milestone in the GitHub issues
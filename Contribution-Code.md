## Pull Request
All changes to the code in the future should be submitted as a PR, and each PR should be reviewed and tested before being merge to the master branch.

Each PR should be submitted with a correspond issue(attach the issue # at the PR description), the issue could be close once the PR is accepted.

Once the PR is accepted and pass all tests at [Travis CI](https://travis-ci.org/CMPUT301F16T18/Unter), it would be merged to the master branch.


## Style Guide

[Google Java Style Guid](https://google.github.io/styleguide/javaguide.html)  

1. Please follow thoese coding guidlines
2. Use 4 spaces as indention

## Setup

[Code Style file for Android Studio](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml)

```
$ wget https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml)
$ cp intellij-java-google-style.xml ~/Library/Preferences/AndroidStudio2.1/codestyles
```

Go to `Preferences -> Editor -> Code Style -> Java`, select `GoogleStyle`

## Note
* Android Studio 2.1.3
* JDK 1.7.0_79
* CompiledSdkVersion 23
* BuildToolsVersion 22.0.1

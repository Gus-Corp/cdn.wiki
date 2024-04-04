Welcome to the cdn wiki!

# Introduction
The cdn is a public repository that stores every assets that comes in the context of the gus-corp source code.
Github also make the assets available publicly, that's why it is used as a free CDN.

This gives us the hability to host all our assets for free, as well as versioning every changes made.

```mermaid
classDiagram
    class GithubRepo {
    }

    class Internet {
    }

    class GusCorpHostedApps {
    }

    GithubRepo -- Internet
    Internet -- GusCorpHostedApps
```

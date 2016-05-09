Every repository consists of 4 types of branches

## Development

This is the default branch for every project. This branch contains the code under active development. In normal circumstances you should not push code straight to development. Submit a pull-request to merge a feature branch into development instead.


## Master

This branch should always contain the latest **stable** release. Normally you should not be pushing to this branch. 

In the case you really need to push to master. Submit a pull-request to merge a hotfix branch into master instead.

Every push to Master will be tagged with a release and a version number. We will use [Semantic Versioning](http://semver.org/) as our standard.

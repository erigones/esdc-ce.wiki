# Contribution Guide

We are happy with any volunteers involvement in Danube Cloud. If you would like to help us, there are multiple ways to do so. Depending on your skills and type of work you would like to do (doesn’t have to be development), we encourage you to start with any of the following:

## Write a blog post, get involved in social media or make a speech

You can help out by spreading the word about Danube Cloud, or join our community and help others or share your ideas and experiences with people in community.

## Update documentation

The [official user guide](https://github.com/erigones/esdc-docs) is used to guide users the right way. If you don't know how to do something, we probably missed it in the user guide. Documentation is a never ending process so we welcome any improvement suggestions, feel free to create issues in the [esdc-docs bug tracker](https://github.com/erigones/esdc-docs/issues).

## Create VM images

[Our image repository](https://images.erigones.org) currently consists only of few basic VM images. If you create an image and think that others could also benefit from using it, just give us a shout, and we will be happy to add your image to our repository. You may also be interested in our [image machinery](https://github.com/erigones/esdc-factory), which we use to maintain our images (appliances).

## Suggest an improvement, or report a bug

All issues are handled in the [esdc-ce issue tracker](https://github.com/erigones/esdc-ce/issues), if you've found a bug please create an issue for it. For security related issues please send GPG encrypted emails to bugs@erigones.com, by using our [public GPG key](Erigones-GPG).

If there is something you are missing, and wish to be implemented in Danube Cloud, feel free to create an issue and mark it as an enhancement.

## Contributing code to esdc-ce

All development is done on [Github](https://github.com/erigones/esdc-ce), create your own [fork](https://github.com/erigones/esdc-ce/fork), [bootstrap your development environment](esdc-development#quick-start) and you are ready to write some code. Once you are happy with your changes create a [pull request](https://help.github.com/articles/using-pull-requests) and we will review and merge it as soon as we can. To make our review easier please do all your work in a separate [branch](https://git-scm.com/book/en/v1/Git-Branching), if there is a bug for your change ideally include the bug number in the branch name.

### Style convention

While contributing, try to stick to these rules:
* Use PEP-8 style guide with one exception - 120 character line length
* Write Python 2.7 and 3.5 compatible code

## Contributing code to other esdc-* repositories

TODO
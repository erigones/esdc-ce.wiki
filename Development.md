# Danube Cloud Development and Contribution Guide

* [[Contribution Guide]]
* [[Development Environment|esdc-development]]


## Contribution Guide

We are happy with any volunteers involvement in Danube Cloud. If you would like to help us, there are multiple ways to do so. Depending on your skills and type of work you would like to do (doesn’t have to be development), we encourage you to start with any of the following:

### Write a blog post, get involved in social media or make a speech

You can help out by spreading the word about Danube Cloud, or join our community and help others or share your ideas and experiences with people in community.

### Update documentation

The [official user guide](https://github.com/erigones/esdc-docs) is used to guide users the right way. If you don't know how to do something, we probably missed it in the user guide. Documentation is a never ending process so we welcome any improvement suggestions, feel free to create issues in the [esdc-docs bug tracker](https://github.com/erigones/esdc-docs/issues).

### Suggest an improvement, or report a bug

All issues are handled in the [esdc-ce issue tracker](https://github.com/erigones/esdc-ce/issues), if you've found a bug please create an issue for it. For security related issues please send GPG encrypted email to bugs@erigones.com. [Public GPG key](https://github.com/erigones/esdc-ce/wiki/Erigones-GPG)

If there is something you are missing, and wish to be implemented in Danube Cloud, feel free to create an issue and mark it as an enhancement.

### Contributing code to esdc-ce

All development is done on [Github](https://github.com/erigones/esdc-ce), create your own [fork](https://github.com/erigones/esdc-ce/fork), [bootstrap your development environment](#development-environment) and you are ready to write some code. Once you are happy with your changes create a [pull request](https://help.github.com/articles/using-pull-requests) and we will review and merge it as soon as we can. To make our review easier please do all your work in a separate [branch](https://git-scm.com/book/en/v1/Git-Branching), if there is a bug for your change ideally include the bug number in the branch name.

## Development environment

### Quick start

The esdc-ce project requires following application to be up and running, ideally on a CentOS 7 machine:

- [[PostgreSQL/PgBouncer|esdc-postgresql]]
- [[RabbitMQ|esdc-rabbitmq]]
- [[Redis|esdc-redis]]

Your workstation will also require some packages to be installed (dependencies for esdc-ce python requirements):

- python, virtualenv
- python-devel on Centos/Fedora (python-pip, python-virtualenv, libffi-dev and python-dev in Ubuntu)
- libffi-devel
- openssl-devel
- gcc, make
- libevent and libevent-devel in CentOS/Fedora (libevent-dev in Ubuntu) for gevent
- PostgreSQL postgresql-devel in CentOS/Fedora (libpq-dev in Ubuntu) for psycopg2
- zlib-devel (zlib1g-dev in Ubuntu) for PIL
- GeoIP package (GeoIP in CentoOS/Fedora, geoip-bin in Ubuntu). Ubuntu users need to update setting.py (local_settings.py) value for GEOIP_LIBRARY_PATH to '/usr/lib/x86_64-linux-gnu/libGeoIP.so.1' and in Fedora GEOIP_LIBRARY_PATH to '/usr/lib64/libGeoIP.so.1'
- libxslt-devel libxml2-devel (libxslt1-dev libxml2-dev in Ubuntu)


With all the required applications running and dependencies installed you should be able to deploy the project on your workstation:

    bin/ctl.sh init_envs
    bin/ctl.sh deploy

And run a development web server:

    bin/ctl.sh runserver

Of course, this kind of setup does not allow you to work with virtual machines or other objects on a compute node. For this, you will also require a running ErigonOS compute node.
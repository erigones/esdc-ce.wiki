# esdc-ce Development

## Quick start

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
- zlib-devel and libjpeg-turbo-devel (zlib1g-dev in Ubuntu) for PIL
- GeoIP package (GeoIP in CentoOS/Fedora, geoip-bin in Ubuntu). Ubuntu users need to update setting.py (local_settings.py) value for GEOIP_LIBRARY_PATH to '/usr/lib/x86_64-linux-gnu/libGeoIP.so.1' and in Fedora GEOIP_LIBRARY_PATH to '/usr/lib64/libGeoIP.so.1'
- libxslt-devel libxml2-devel (libxslt1-dev libxml2-dev in Ubuntu)


With all the required applications running and dependencies installed you should be able to deploy the project on your workstation:

    bin/ctl.sh init_envs
    bin/ctl.sh deploy

And run the development web server:

    bin/ctl.sh runserver

**NOTE:** Any custom configuration should be placed in `core/local_settings.py` or `core/celery/local_config.py`.

**EXAMPLE local_settings.py**:
    ```python
    DEBUG=True
    ```

**NOTE:** If you intend to integrate some bigger functionality into esdc, please create a separate [esdc third party app](esdc-third-party-apps) for that.

> Of course, this kind of setup does not allow you to work with virtual machines or other objects on a compute node. For this, you will also require a running ErigonOS compute node.
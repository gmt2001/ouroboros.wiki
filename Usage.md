

Command line arguments can be viewed by running:

```
docker run --rm pyouroboros/ouroboros --help
```

## Options
> All command line arguments can be substituted with an environment variable

```sh
usage: ouroboros [-h] [-d DOCKER_SOCKETS [DOCKER_SOCKETS ...]] [-i INTERVAL]
                 [-l {debug,info,warn,error,critical}] [-o]
                 [-m MONITOR [MONITOR ...]] [-n IGNORE [IGNORE ...]] [-c] [-L]
                 [-r REPO_USER] [-R REPO_PASS] [-D {prometheus,influxdb}]
                 [-a PROMETHEUS_ADDR] [-p PROMETHEUS_PORT] [-I INFLUX_URL]
                 [-P INFLUX_PORT] [-U INFLUX_USERNAME] [-x INFLUX_PASSWORD]
                 [-X INFLUX_DATABASE] [-s] [-V]
                 [-w WEBHOOK_URLS [WEBHOOK_URLS ...]]

ouroboros

optional arguments:
  -h, --help            show this help message and exit

Core:
  Configuration of core functionality

  -d DOCKER_SOCKETS [DOCKER_SOCKETS ...], --docker-sockets DOCKER_SOCKETS [DOCKER_SOCKETS ...]
                        Sockets for docker management
                        DEFAULT: "unix://var/run/docker.sock"
                        EXAMPLE: -d unix://var/run/docker.sock tcp://192.168.1.100:2376
  -i INTERVAL, --interval INTERVAL
                        Interval in seconds between checking for updates
                        DEFAULT: 300
  -l {debug,info,warn,error,critical}, --log-level {debug,info,warn,error,critical}
                        Set logging level
                        DEFAULT: info
  -o, --run-once        Single run

Docker:
  Configuration of docker functionality

  -m MONITOR [MONITOR ...], --monitor MONITOR [MONITOR ...]
                        Which container(s) to monitor
                        DEFAULT: All
  -n IGNORE [IGNORE ...], --ignore IGNORE [IGNORE ...]
                        Container(s) to ignore
                        EXAMPLE: -n container1 container2
  -c, --cleanup         Remove old images after updating
  -L, --latest          Check for latest image instead of pulling current tag
  -r REPO_USER, --repo-user REPO_USER
                        Private docker registry username
                        EXAMPLE: foo@bar.baz
  -R REPO_PASS, --repo-pass REPO_PASS
                        Private docker registry password
                        EXAMPLE: MyPa$$w0rd

Data Export:
  Configuration of data export functionality

  -D {prometheus,influxdb}, --data-export {prometheus,influxdb}
                        Enable exporting of data for chosen option
  -a PROMETHEUS_ADDR, --prometheus-addr PROMETHEUS_ADDR
                        Bind address to run Prometheus exporter on. Has no effect without --data-export prometheus
                        DEFAULT: 127.0.0.1
  -p PROMETHEUS_PORT, --prometheus-port PROMETHEUS_PORT
                        Port to run Prometheus exporter on. Has no effect without --data-export prometheus
                        DEFAULT: 8000
  -I INFLUX_URL, --influx-url INFLUX_URL
                        URL for influxdb, Has no effect without --data-export influxdb
                        DEFAULT: 127.0.0.1
  -P INFLUX_PORT, --influx-port INFLUX_PORT
                        PORT for influxdb, Has no effect without --data-export influxdb
                        DEFAULT: 8086
  -U INFLUX_USERNAME, --influx-username INFLUX_USERNAME
                        Username for influxdb, Has no effect without --data-export influxdb
                        DEFAULT: root
  -x INFLUX_PASSWORD, --influx-password INFLUX_PASSWORD
                        Password for influxdb, Has no effect without --data-export influxdb
                        DEFAULT: root
  -X INFLUX_DATABASE, --influx-database INFLUX_DATABASE
                        Database for influxdb, Required if using influxdb. Has no effect without --data-export influxdb.
                        DEFAULT: root
  -s, --influx-ssl      Use SSL when connecting to influxdb
  -V, --influx-verify-ssl
                        Verify SSL certificate when connecting to influxdb
  -w WEBHOOK_URLS [WEBHOOK_URLS ...], --webhook-urls WEBHOOK_URLS [WEBHOOK_URLS ...]
                        Webhook POST urls
                        EXAMPLE: -w https://domain.tld/1234/asdf http://123.123.123.123:4040/re235

EXAMPLE: ouroboros -d tcp://1.2.3.4:5678 -i 20 -m container1 container2 -l warn
```

## Config File

You can provide a docker env file to supplement a config file with all the above listed arguments by utilizing the supported environment variables.

```sh
docker run -d --name ouroboros \
  --env-file env.list \
  -v /var/run/docker.sock:/var/run/docker.sock \
  pyouroboros/ouroboros
```

Sample `env.list`:

```
DOCKER_SOCKETS=tcp://localhost:2375
INTERVAL=60
MONITOR="container_1 container_2"
```

## Examples
### Change update frequency

An `interval` argument can be supplied to change how often ouroboros checks the remote docker registry for image updates (in seconds).

> Default is 300s

```bash
docker run -d --name ouroboros \
  -v /var/run/docker.sock:/var/run/docker.sock \
  pyouroboros/ouroboros --interval 600
```

### Monitor select containers

By default, ouroboros will monitor all running docker containers, but can be overridden to only monitor select containers by passing a `monitor` argument which supports an infinite amount of container names.

> Default is all

```bash
docker run -d --name ouroboros \
  -v /var/run/docker.sock:/var/run/docker.sock \
  pyouroboros/ouroboros --monitor container_1 container_2 container_3
```

### Change loglevel

The amount of logging details can be supressed by providing a `loglevel` argument.

> Default is info

```bash
docker run -d --name ouroboros \
  -v /var/run/docker.sock:/var/run/docker.sock \
  pyouroboros/ouroboros --loglevel debug
```

### Update all containers and quit ouroboros

If you prefer ouroboros didn't run all the time and only update all of your running containers in one go, provide the `runonce` argument and ouroboros will terminate itself after updating all your containers one time.

> Default is `False`

```bash
docker run -d --name ouroboros \
  -v /var/run/docker.sock:/var/run/docker.sock \
  pyouroboros/ouroboros --runonce
```

### Remove old docker images

Ouroboros has the option to remove the older docker image if a new one is found and the container is then updated. To tidy up after updates, pass the `cleanup` argument.

> Default is `False`

```bash
docker run -d --name ouroboros \
  -v /var/run/docker.sock:/var/run/docker.sock \
  pyouroboros/ouroboros --cleanup
```

### Prometheus metrics

Ouroboros keeps track of containers being updated and how many are being monitored. Said metrics are exported using [prometheus](https://prometheus.io/). Metrics are collected by ouroboros with or without this flag, it is up to you if you would like to expose the port or not. You can also bind the http server to a different interface for systems using multiple networks. `--metrics-port` and `--metrics-addr` can run independently of each other without issue.

#### Port

> Default is `8000`

```bash
 docker run -d --name ouroboros \	 ://my-webhook-1 https://my-webhook-2
   -p 5000:5000 \	 ://my-webhook-1 https://my-webhook-2
   -v /var/run/docker.sock:/var/run/docker.sock \	 ://my-webhook-1 https://my-webhook-2
   pyouroboros/ouroboros --metrics-port 5000	 ://my-webhook-1 https://my-webhook-2
 ```

You should then be able to see the metrics at http://localhost:5000/

#### Bind Address

Ouroboros allows you to bind the exporter to a different interface using the `--metrics-addr` argument. This works better for the CLI since docker networks always use `172.*.*.*` addresses, unless you have a very specific config.

> Default is `0.0.0.0`

```bash
docker run -d --name ouroboros \
  -p 8000:8000 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  pyouroboros/ouroboros --metrics-addr 10.0.0.1
```

Then access via http://10.0.0.1:8000/

**Example text from endpoint:**

```
# HELP containers_updated_total Count of containers updated
# TYPE containers_updated_total counter
containers_updated_total{container="all"} 2.0
containers_updated_total{container="alpine"} 1.0
containers_updated_total{container="busybox"} 1.0
# TYPE containers_updated_created gauge
containers_updated_created{container="all"} 1542152615.625264
containers_updated_created{container="alpine"} 1542152615.6252713
containers_updated_created{container="busybox"} 1542152627.7476819
# HELP containers_being_monitored Count of containers being monitored
# TYPE containers_being_monitored gauge
containers_being_monitored 2.0
```

### Webhook Notifications

See [notifications](#notifications)

 > Default is `None`

 ```bash
docker run -d --name ouroboros \
  -v /var/run/docker.sock:/var/run/docker.sock \
  pyouroboros/ouroboros --webhook-urls http://my-webhook-1 https://my-webhook-2
```
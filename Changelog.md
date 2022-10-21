## Unreleased

* support DNSSEC task type
* fix status report output
* binaries for aarch64 & x86_64 macOS
* packages for Debian 11, Ubuntu 22.04, and RHEL 9

## 1.4.1 - 2022-10-21

* fix env var fallback for command line args

## 1.4.0 - 2022-07-06

* support multiple regions in one process
* accept inbound TCP & UDP traffic

## 1.3.0 - 2022-05-30

* add agent control interface
* add Debian CA certs to Docker image
* add optional OpenTelemetry exporter
* update all dependencies
* instrument task execution

## 1.2.0 - 2022-04-10

* add knock subcommand
* add New Relic exporter
* use random source port for knock probes
* use tracing-subscriber logger
* increment log level on SIGUSR2

## 1.1.0 - 2022-03-23

* include agent public IPv4 & IPv6 addresses in status reports
* dependency updates including significant TLS & DNS-related changes
* use bound local address for DNS resolution & query tasks

## 1.0.0 - 2022-02-03

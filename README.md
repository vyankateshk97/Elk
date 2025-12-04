# ELK Stack Auto Installation Script

This script automates the installation and configuration of **Elasticsearch**, **Kibana**, and **Logstash**, including SSL certificate generation, password setup, and service configuration.

---

## Features

* Installs ELK Stack (.deb packages)
* Generates CA & node certificates using `elasticsearch-certutil`
* Configures Elasticsearch, Kibana, and Logstash with SSL
* Automatically resets passwords for `elastic` and `kibana_system`
* Updates Kibana & Logstash configs with new passwords
* Starts and enables all services
* Fully automated and beginner-friendly

---

## Requirements

Create a configuration file named:

```
elk_config.conf
```

### Example `elk_config.conf`

```ini
# Installation Path
ELK_FILE_PATH="/opt/elk"

# Elastic Versions
ELASTIC_VERSION="8.14.3"
KIBANA_VERSION="8.14.3"
LOGSTASH_VERSION="8.14.3"

# DNS Name
ELASTIC_DNS="isoc.elk.local"

# Password for elastic/kibana_system
USER_PASSWORD="YourStrongPassword"

# Elasticsearch Config
cluster_name="node-cluster"
node_name="master"
data_path="/var/lib/elasticsearch"
logs_path="/var/log/elasticsearch"

http_key="/etc/elasticsearch/certs/master.key"
http_crt="/etc/elasticsearch/certs/master.crt"
ca_crt="/etc/elasticsearch/certs/ca.crt"

# Kibana Config
kibana_user="kibana_system"
kibana_ca="/etc/kibana/certs/ca.crt"
kibana_crt="/etc/kibana/certs/my-kibana.crt"
kibana_key="/etc/kibana/certs/my-kibana.key"

# Logstash Config
logstash_ca="/etc/logstash/certs/ca.crt"
logstash_data="/var/lib/logstash"
logstash_logs="/var/log/logstash"
logstash_node="logstash"
logstash_config="/etc/logstash/conf.d/*.conf"
elasticsearch_user="elastic"
```

---

## How to Use

### 1. Make the script executable

```bash
chmod +x elk_auto_install.sh
```

### 2. Run as root

```bash
sudo ./elk_auto_install.sh
```

---

## What the Script Does

* Loads configuration variables from `elk_config.conf`
* Downloads Elasticsearch, Kibana, and Logstash packages
* Installs ELK components
* Generates CA and node certificates
* Updates `/etc/hosts` with DNS entry
* Configures Elasticsearch with full security
* Configures Kibana with SSL + credentials
* Configures Logstash with SSL + monitoring
* Automatically resets ELK built-in passwords
* Restarts and enables all services

---

## Supported Systems

* Ubuntu 20.04
* Ubuntu 22.04
* Debian-based systems
* BOSS Linux

---

## Notes

* This script **overwrites** ELK configuration files.
* It adds DNS entry to `/etc/hosts`.
* Ensure your DNS value in the config file is correct.

---

## Contributing

Feedback and pull requests are welcome.


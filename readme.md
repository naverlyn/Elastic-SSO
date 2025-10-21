# Elasticsearch Stack using SSO (probably still unauthenticated, will updated when i'm not busy)

## PostgreSQL
Create database for keycloak to initialize the resources.
```
CREATE DATABASE keycloak OWNER ro;
```
Don't forget after create database, add keycloak IP into pg_hba.conf for connection.
```
# ----------------------
# Authentication Records
# ----------------------
#
# This file controls: which hosts are allowed to connect, how clients
# are authenticated, which PostgreSQL user names they can use, which
# databases they can access.  Records take one of these forms:

host    keycloak        xeana   <keycloak-ip>/24       trust


# Allow replication connections from localhost, by a user with the
# replication privilege.
host    replication     all             <keycloak-ip>/24       ident
```
database are ready to go.

## Keycloak
edit keycloak.conf to initialize database from postgres
```
# Basic settings for running in production. Change accordingly before deploying the server.

# Database

# The database vendor.
db=postgres
# The username of the database user.
db-username=ro
# The password of the database user.
db-password=superuser
# The full database JDBC URL. If not provided, a default URL is set based on the selected database vendor.
db-url=jdbc:postgresql://<postgresql-ip>/keycloak
# Observability
# If the server should expose healthcheck endpoints.
health-enabled=true
# If the server should expose metrics endpoints.
metrics-enabled=true
# HTTP
# The file path to a server certificate or certificate chain in PEM format.
https-certificate-file=/path/to/certs/cert.pem
# The file path to a private key in PEM format.
https-certificate-key-file=/path/to/certs/keycloak.pem
# The proxy address forwarding mode if the server is behind a reverse proxy.
#proxy=reencrypt
# Do not attach route to cookies and rely on the session affinity capabilities from reverse proxy
#spi-sticky-session-encoder-infinispan-should-attach-route=false
# Hostname for the Keycloak server.
hostname=keycloak.local
```
start keycloak from `./bin/kc.sh start-dev` and access keycloak webui using `http://<keycloak-ip>:8080` 
Login into your master realm
![Keycloak Login](https://i.imgur.com/1qor3sd.png)
Go to Realms > Manage Realms > Create
![Add Realm](https://i.imgur.com/0bcttnr.png)
After creating realms, go to Clients > Create Client. For example:
![Create Client #1](https://i.imgur.com/dAYu5PU.png)
Then Next, if it's confidential, make sure client authorization is ON and authorization is ON, also check Direct access grants.
![Create Client #2](https://i.imgur.com/dQ73Fvc.png)
Then Next, add your kibana URL and callback, for example.
![Create Client #3](https://i.imgur.com/WI4bf0d.png)
and then save.
Next, go to Keys, set into like this. This is for keycloak and elasticsearch exchange the token.
![Keys JWKS](https://i.imgur.com/Pbxd2P6.png)
Keycloak are ready to go.

### BONUS
create service init for keycloak, save it into `/etc/systemd/system/keycloak.service`
```
[Unit]
Description=Keycloak Services
After=network.target

[Service]
WorkingDirectory=/path/to/keycloak-26.4.0
ExecStart=sh /path/to/keycloak-26.4.0/bin/kc.sh start-dev
Restart=on-failure
#User=usr

[Install]
WantedBy=multi-user.target
```
After that, reload the daemon
```
sudo systemctl daemon-reload
```
and check if the service are up or not.
```
sudo systemctl status keycloak
```

## Elasticsearch
Add `elasticsearch/elasticsearch.yml` into your elasticsearch configuration
```
# add this to bottom of your elasticsearch configuration

xpack.security.authc.token.enabled: true
# OpenID Connect realm token credentials
# References: https://www.elastic.co/docs/deploy-manage/users-roles/cluster-or-deployment-auth/openid-connect
xpack.security.authc.realms.oidc.kibana:
  enabled: true
  order: 0
  rp.client_id: "clientName" # realm client name
  rp.response_type: code
  rp.redirect_uri: "https://<kibana-ip>:5601/api/security/oidc/callback"
  op.issuer: "https://<keycloak-ip>:8443/realms/kibana/"
  op.authorization_endpoint: "https://<keycloak-ip>:8443/realms/kibana/protocol/openid-connect/auth"
  op.token_endpoint: "https://<keycloak-ip>:8443/realms/kibana/protocol/openid-connect/token"
  op.jwkset_path: "https://<keycloak-ip>:8443/realms/kibana/protocol/openid-connect/certs"
  #op.userinfo_endpoint: "https://192.168.124.20:8443/realms/kibana/protocol/openid-connect/userinfo"
  rp.post_logout_redirect_uri: "https://<kibana-ip>:5601/security/logged_out"
  claims.principal: name
  ssl.certificate_authorities: ["/etc/elasticsearch/certs/keycloak/cert.pem"] # normally, when you use HTTPS on keycloak, you should copy CA into elasticsearch env for validation. turn this off if you use HTTP instead of HTTPS (like start-dev or --http-enabled=true)
  #claims.group:
```
Save it, and then restart elasticsearch. If you add correctly, should be running just fine when accessing or curl your elasticsearch.
Reference: [Securing your application | Keycloak](https://www.keycloak.org/securing-apps/oidc-layers)

## Kibana
Add `kibana/kibana.yml` into your kibana configuration
```
# add this into the bottom of your kibana configuration

# OpenID Connect
xpack.security.authc.providers:
  oidc.kibana:
    order: 0 # recheck from elasticsearch cluster where are the orders into keycloak realm.
    realm: "kibana" # realm name form your keycloak.
    description: "Log in with Keycloak"
  basic.basic1: # login with elastic credential.
    order: 1
```
Note: Make sure your order to keycloak is right, if you set order to 0 on elasticsearch, set 0 too in kibana, etc.

Restart kibana to see a new login button.
![Keycloak Login on Kibana](https://i.imgur.com/hup1KhJ.png)


# Obstacles
```
- Keycloak remains unauthenticated while role mapping on elasticsearch are set
```

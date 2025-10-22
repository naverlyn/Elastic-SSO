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
  rp.client_id: "kibana-webui"
  rp.response_type: code
  rp.redirect_uri: "https://<kibana.ip>:5601/api/security/oidc/callback"
  op.issuer: "https://<keycloak-ip>:8443/realms/kibana"
  op.authorization_endpoint: "https://<keycloak-ip>:8443/realms/kibana/protocol/openid-connect/auth"
  op.token_endpoint: "https://<keycloak-ip>:8443/realms/kibana/protocol/openid-connect/token"
  op.jwkset_path: "https://<keycloak-ip>:8443/realms/kibana/protocol/openid-connect/certs"
  #op.userinfo_endpoint: "https://192.168.124.20:8443/realms/kibana/protocol/openid-connect/userinfo"
  rp.post_logout_redirect_uri: "https://<kibana-ip>:5601/security/logged_out"
  claims.principal: name
  ssl.certificate_authorities: ["/path/to/keycloak/cert.pem"]
  #claims.groups: "<example-url>/claims/groups" uneeded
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
- Keycloak remains unauthenticated while role mapping on elasticsearch are set (fixed)
```

# Fix

## Keycloak
Check if fine grain openID are set the id tokenize authorization to RS256 on Client > Advanced
![OpenID fine grain configuration](https://i.imgur.com/Fwh6a7u.png)



## Kibana
double check the Roles on Stack Management > Role Mappings and set mapping to realm.name = (yourRealmName) or something. For Example, i'm using realm.name
![Role Mapping](https://i.imgur.com/qKK27CV.png)
Restart Elasticsearch and Kibana service

Expected output log from Elasticsearch when logging in:
```
[2025-10-22T14:09:46,272][TRACE][o.e.x.s.a.o.OpenIdConnectAuthenticator] [node-1] OpenID Connect Provider redirected user to [/api/security/oidc/callback?state=QR0VeZGNviPcpQ8kyQMf_YcwSfbORQTjjqy0Kew5a04&session_state=5b9a3929-0df8-d5ad-2206-50ceb35cc5bc&iss=https%3A%2F%2Fxeana.keycloak.local%3A8443%2Frealms%2Fkibana&code=6a3fa848-492c-f769-fa14-d6188b0f896a.5b9a3929-0df8-d5ad-2206-50ceb35cc5bc.61fda6f2-e3ce-4643-b81f-24752b084f93]. Expected Nonce is [F7k_ZH2shPmDEHPUOnqoACJ7xtX_mQtre2vJLr3ScT8] and expected State is [QR0VeZGNviPcpQ8kyQMf_YcwSfbORQTjjqy0Kew5a04]
[2025-10-22T14:09:46,430][DEBUG][o.e.x.s.a.o.OpenIdConnectAuthenticator] [node-1] effective HTTP connection keep-alive: [180000]ms
[2025-10-22T14:09:46,572][TRACE][o.e.x.s.a.o.OpenIdConnectAuthenticator] [node-1] Successfully exchanged code for ID Token [com.nimbusds.jwt.SignedJWT@7cafcace] and Access Token [ey***ZQ]
[2025-10-22T14:09:46,595][DEBUG][o.e.x.s.a.o.OpenIdConnectAuthenticator] [node-1] ID Token Header: {"kid":"O5a4VixYxwu4tiY__x57VWAJ0PP_inGdsR6D-46lYpo","typ":"JWT","alg":"RS256"}
[2025-10-22T14:09:46,661][TRACE][o.e.x.s.a.o.OpenIdConnectAuthenticator] [node-1] Received and validated the Id Token for the user: [{"at_hash":"t4SajuEG1tuvLVcCQCeZDg","sub":"da133719-c243-4781-bed9-ab094f256e01","email_verified":false,"iss":"https://xeana.keycloak.local:8443/realms/kibana","typ":"ID","preferred_username":"halow","given_name":"a","nonce":"F7k_ZH2shPmDEHPUOnqoACJ7xtX_mQtre2vJLr3ScT8","sid":"5b9a3929-0df8-d5ad-2206-50ceb35cc5bc","aud":"kibana-webui","acr":"1","azp":"kibana-webui","auth_time":1761116985,"name":"a as","exp":1761117106,"iat":1761116986,"family_name":"as","jti":"b299dce9-7efa-6c70-38d9-9a0fc438b776","email":"a@a.com"}]
[2025-10-22T14:09:46,663][DEBUG][o.e.x.s.a.o.OpenIdConnectAuthenticator] [node-1] OP returned an access token but the UserInfo endpoint is not configured.
```
Kibana
```
Oct 22 14:09:46 xeana.Kibana.local kibana[2332]: [2025-10-22T14:09:46.120+07:00][INFO ][plugins.security.authentication] Performing login attempt with "oidc" provider.
Oct 22 14:09:48 xeana.Kibana.local kibana[2332]: [2025-10-22T14:09:48.570+07:00][INFO ][plugins.security.authentication] Login attempt with "oidc" provider succeeded (requires redirect: true).
```

will update periodically

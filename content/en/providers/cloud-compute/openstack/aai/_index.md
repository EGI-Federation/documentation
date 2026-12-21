---
title: "Check-in"
weight: 10
type: "docs"
description: >
  Authentication and Authorization integration
---

The integration of OpenStack service providers into the EGI Check-in is a
two-step process:

1. Test integration with the demo instance of EGI Check-in. This will allow you
   to check the complete functionality of the system without affecting the
   production Check-in service.
1. Once the integration is working correctly, register your provider with the
   production instance of EGI Check-in to allow members of the EGI User
   Community to access your service.

## Prerequisites

This documentation assumes you have working Keystone deployment behind an HTTP
server (Apache is used in this documentation, but other options should work if
there is OpenID connect/OAuth2.0 support).

Keystone must be accessible through HTTPS.

## Registration into Check-in demo instance

As a first step, you need to register a new client in the
[EGI Federation Registry](https://aai.egi.eu/federation) to obtain the OAuth2.0
credentials for your site.

Make sure that you fill in the following options:

- _General_ tab:

  > - Set _Integration Environment_ to _Demo_ and fill the form with the
  >   information about your Service.

- _Protocol Specific_ tab:

  > - Set _Select Protocol_ to _OIDC Service_
  > - Set redirect URL to
  >   `https://<your keystone endpoint>/v3/auth/OS-FEDERATION/websso/openid/redirect`.
  >   Recent versions of OpenStack may deploy Keystone at `/identity/`, be sure
  >   to use the right URL.
  > - Enable _openid_, _profile_, _email_, _entitlements_ in the **Scope** field
  > - Enable _authorization code_ in the **Grant Types** field
  > - Set _Proof Key for Code Exchange (PKCE) Code Challenge Method_ to _SHA-256
  >   hash algorithm (recommended)_
  > - Make sure _Allow calls to the Introspection Endpoint?_ is enabled in
  >   **Introspection** field

Submit the request for review by the Check-in operations team. Once the request
has been approved, you will get a client ID and client secret. Save them for the
following steps.

## Apache setup

Keystone relies on Apache's OpenID Connect. This documentation uses
[mod_auth_openidc](https://github.com/OpenIDC/mod_auth_openidc).

You can find below a sample configuration for your virtual host in Apache, using
the client ID and secret obtained in the Federation Registry:

```ApacheConf
OIDCResponseType "code"
OIDCClaimPrefix "OIDC-"
OIDCClaimDelimiter ;
OIDCScope "openid profile email entitlements"
OIDCProviderMetadataURL https://aai-demo.egi.eu/auth/realms/egi/.well-known/openid-configuration
# PKCE method
OIDCPKCEMethod S256
OIDCClientID <client id>
OIDCClientSecret <client secret>
OIDCCryptoPassphrase <some crypto pass phrase>
OIDCRedirectURI https://<your keystone endpoint>/v3/auth/OS-FEDERATION/websso/openid/redirect

# OAuth for CLI access
OIDCOAuthIntrospectionEndpoint https://aai-demo.egi.eu/auth/realms/egi/protocol/openid-connect/token/introspect
OIDCOAuthClientID <client id>
OIDCOAuthClientSecret <client secret>

# Increase Shm cache size for supporting long entitlements
OIDCCacheShmEntrySizeMax 65536

<Location ~ "/v3/auth/OS-FEDERATION/websso/openid">
        AuthType openid-connect
        Require valid-user
</Location>

<Location ~ "/v3/OS-FEDERATION/identity_providers/egi.eu/protocols/openid/auth">
        Authtype oauth20
        Require valid-user
</Location>
```

Be sure to enable the `mod_auth_oidc` module in Apache, in Ubuntu:

```shell
sudo a2enmod auth_openidc
```

### Multiple Keystone servers

If you have multiple keystone server, configure an alternative caching mechanism
as per <https://github.com/zmartzone/mod_auth_openidc/wiki/Caching>

For example, using memcache

```ApacheConf
OIDCCacheType memcache
OIDCMemCacheServers "memcache1 memcache2 memcache3"
```

{{% alert title="Note" color="info" %}} If running Keystone behind a proxy, make
sure to correctly set the X-Forwarded-Proto and X-Forwarded-Port request
headers, e.g. for haproxy:

```plaintext
http-request set-header X-Forwarded-Proto https if { ssl_fc }
http-request set-header X-Forwarded-Proto http if !{ ssl_fc }
http-request set-header X-Forwarded-Port %[dst_port]
```

{{% /alert %}}

## Enable Keystone federation

Once Apache is ready, you can configure keystone to support federation. In
`keystone.conf`, include `openid` in the `[auth]` section as one of the
authentication methods:

```ini
[auth]
# This may change in your installation
# add openid to the list of the methods you support
methods = password, token, openid
```

Add an `[openid]` section as follows:

```ini
[openid]
# this is the attribute in the Keystone environment that will define the
# identity provider
remote_id_attribute = HTTP_OIDC_ISS
```

Add your horizon host as trusted dashboard to the `[federation]` section:

```ini
[federation]
trusted_dashboard = https://<your horizon>/dashboard/auth/websso/
```

Finally copy the default template for managing the tokens in horizon to
`/etc/keystone/sso_callback_template.html`. This template can be found in
keystone git repository at
`https://github.com/openstack/keystone/blob/master/etc/sso_callback_template.html`

<!-- markdownlint-disable line-length -->

```shell
curl -L https://raw.githubusercontent.com/openstack/keystone/master/etc/sso_callback_template.html \
    > /etc/keystone/sso_callback_template.html
```

<!-- markdownlint-enable line-length -->

Now restart your Apache and so you can add EGI Check-in to the Keystone
configuration.

### egi.eu identity provider

First, create a new `egi.eu` identity provider with remote id
`https://aai-demo.egi.eu/auth/realms/egi`:

```shell
$ openstack identity provider create --remote-id https://aai-demo.egi.eu/auth/realms/egi egi.eu
+-------------+-----------------------------------------+
| Field       | Value                                   |
+-------------+-----------------------------------------+
| description | None                                    |
| domain_id   | 1cac7817dafb4740a249cc9ca6b14ea5        |
| enabled     | True                                    |
| id          | egi.eu                                  |
| remote_ids  | https://aai-demo.egi.eu/auth/realms/egi |
+-------------+-----------------------------------------+
```

Check the name of the egi.eu domain name:

```shell
$ openstack domain show -f value -c name $(openstack identity provider show -f value -c domain_id egi.eu)
```

Set the name to egi.eu (if it was set to random auto-generated number), this
will facilitate the transition from `aai-demo.egi.eu` to `aai.egi.eu` later on:

```shell
$ openstack domain set --name egi.eu $(openstack identity provider show -f value -c domain_id egi.eu)
```

Create a group and add a domain-wide role for auditing purposes (see
[Users](../#federated-users)]):

```shell
# Support for https://operations-portal.egi.eu/vo/view/voname/cloud.egi.eu
$ openstack group create --domain egi.eu egi-staff
$ openstack role add --domain egi.eu --group egi-staff reader
```

Every VO you want to support should be mapped to a local project. The `ops` VO
is used by [EGI monitoring](../../../../internal/monitoring/) to ensure the
correct functioning of your site. Create a group for this vo and add the group
as a member of it:

```shell
# Support for https://operations-portal.egi.eu/vo/view/voname/ops
$ openstack group create ops
$ openstack role add --domain egi.eu --group ops --project <your local ops project> member
```

Now you can define the mapping of EGI Check-in users into the groups you just
created and restrict with the `OIDC-entitlements` attribute which users will be
members of those groups. Substitute the group IDs to the adequate values for
your deployment:

```shell
$ cat mapping.egi.json
[
    {
        "local": [
            {
                "user": {
                    "name": "{0}",
                    "email": "{1}"
                },
                "group": {
                    "id": "<ops_group_ID>"
                }
            }
        ],
        "remote": [
            {
                "type": "OIDC-sub"
            },
            {
                "type": "OIDC-email"
            },
            {
                "type": "OIDC-iss",
                "any_one_of": [
                    "https://aai-demo.egi.eu/auth/realms/egi"
                ]
            },
            {
                "type": "OIDC-entitlements",
                "regex": true,
                "any_one_of": [
                    "(?<![:\\w-])urn:egi\\.eu:group:ops:role=vm_operator#aai\\.egi\\.eu(?![:\\w-])"
                ]
            }
        ]
    },
    {
        "local": [
            {
                "user": {
                    "name": "{0}",
                    "email": "{1}"
            },
            "group": {
                    "id": "<egi-staff_group_ID>"
                }
            }
        ],
        "remote": [
            {
                "type": "OIDC-sub"
            },
            {
                "type": "OIDC-email"
            },
            {
                "type": "OIDC-iss",
                "any_one_of": [
                    "https://aai.egi.eu/auth/realms/egi"
                ]
            },
            {
                "type": "OIDC-entitlements",
                "regex": true,
                "any_one_of": [
                    "(?<![:\\w-])urn:egi\\.eu:group:cloud\\.egi\\.eu:role=auditor#aai\\.egi\\.eu(?![:\\w-])"
                ]
            }
        ]
    }
]
```

{{% alert title="Note" color="Info" %}} Note the use of the `OIDC-email` in the
mapping will allow to store the user's email in your local
database.{{% /alert %}}

Create the mapping in Keystone:

```shell
$ openstack mapping create --rules mapping.egi.json egi-mapping
```

Finally, create the federated protocol with the identity provider and mapping
created before:

```shell
$ openstack federation protocol create \
            --identity-provider egi.eu \
            --mapping egi-mapping openid
+-------------------+-------------+
| Field             | Value       |
+-------------------+-------------+
| id                | openid      |
| identity_provider | egi.eu      |
| mapping           | egi-mapping |
+-------------------+-------------+
```

Keystone is now ready to accept EGI Check-in credentials.

## Horizon Configuration

Edit your local_settings.py to include the following values:

```python
# Enables keystone web single-sign-on if set to True.
WEBSSO_ENABLED = True

# Allow users to choose between local Keystone credentials or login
# with EGI Check-in
WEBSSO_CHOICES = (
    ("credentials", _("Keystone Credentials")),
    ("openid", _("EGI Check-in")),
)
```

Once horizon is restarted you will be able to choose \"EGI Check-in\" for login.

## CLI Access

The
[OpenStack Client](https://docs.openstack.org/developer/python-openstackclient/)
has built-in support for using OpenID Connect Access Tokens to authenticate. You
first need to get a valid Access Token from EGI Check-in (e.g. from
<https://aai-demo.egi.eu/token/>) and then use it in a command like:

<!-- markdownlint-disable line-length -->

```shell
$ openstack --os-auth-url https://<your keystone endpoint>/v3 \
            --os-auth-type v3oidcaccesstoken --os-protocol openid \
            --os-identity-provider egi.eu \
            --os-access-token <your access token> \
            token issue
+---------+---------------------------------------------------------------------------------------+
| Field   | Value                                                                                 |
+---------+---------------------------------------------------------------------------------------+
| expires | 2017-05-23T11:24:31+0000                                                              |
| id      | gAAAAABZJA3fbKX....nEMAPi-IsFOCkU9QWGTISYElzYJsI3z0SJGs7QsTJv4aJQq0JDJUBz6uE85SqXDj3  |
| user_id | 020864ea9415413f9d706f6b473dbeba                                                      |
+---------+---------------------------------------------------------------------------------------+
```

<!-- markdownlint-enable line-length -->

## Move to EGI Check-in production instance

Once tests in the demo instance of Check-in are successful, you can move to the
production instance. Go to
[EGI Federation Registry](https://aai.egi.eu/federation) and submit a Service
Request for the production instance of EGI Check-in. After the approval of the
request, you will need to update your configuration as follows:

- Update the `remote-id` of the identity provider:

  ```shell
  openstack identity provider set --remote-id https://aai.egi.eu/auth/realms/egi egi.eu
  ```

- Update the `OIDC-iss` filter in your mappings, e.g.:

  ```shell
  sed -i 's/aai-demo.egi.eu/aai.egi.eu/' mapping.egi.json
  openstack mapping set --rules mapping.egi.json egi-mapping
  ```

- Update Apache configuration to use `aai.egi.eu` instead of `aai-demo.egi.eu`,
  mainly this should be setting these values:

  ```ApacheConf
  OIDCProviderMetadataURL https://aai.egi.eu/auth/realms/egi/.well-known/openid-configuration
  OIDCOAuthIntrospectionEndpoint https://aai.egi.eu/auth/realms/egi/protocol/openid-connect/token/introspect
  ```

{{% alert title="Changes in the client settings" color="info" %}} If you want to
make any changes to the client configuration, you need to submit a
reconfiguration request through the
[Federation Registry](https://aai.egi.eu/federation). {{% /alert %}}

### Additional VOs

Once `ops` VO is working, you can include any further VOs you want to support as
documented in the [VO Configuration guide](../vo-config).

## Optional: multiple OIDC providers

If your OpenStack deployment needs to support multiple identity providers
(besides EGI Check-in) you will need to configure:

- configure `mod_auth_openidc` to support
  [multiple providers](https://github.com/zmartzone/mod_auth_openidc/wiki/Multiple-Providers#discovery)
  so the Horizon access works, and
- Add [`mod_oauth2`](https://github.com/OpenIDC/mod_oauth2) for enabling access
  through CLI/API with EGI tokens.

### `mod_auth_openidc` configuration

First, create a directory to host each of the providers configuration, in our
case we will use `/var/lib/apache2/oidc/metadata`, but adapt this to your
specific needs. Ensure this directory is writeable by the user running apache:

```shell
mkdir -p /var/lib/apache2/oidc/metadata
chown -R www-data:www-data /var/lib/apache2/oidc/metadata
```

Set in your Apache configuration the `OIDCMetadataDir` pointing to that
directory

```ApacheConf
OIDCMetadataDir /var/lib/apache2/oidc/metadata
```

You may remove the `OIDCProviderMetadataURL`, `OIDCClientID` and
`OIDCClientSecret` options from the Apache configuration as these will be now
set in new files created in the metadata directory. For every provider you will
support, you need to create 3 files:

1. `<urlencoded-issuer-value-with-https-prefix-and-trailing-slash-stripped>.provider`
   with the OpenID Connect Discovery OP JSON metadata. The easiest way to create
   this file is getting its content from the OIDC server itself. For EGI
   Check-in:

   ```shell
   curl https://aai.egi.eu/auth/realms/egi/.well-known/openid-configuration > \
        /var/lib/apache2/oidc/metadata/aai.egi.eu%2Fauth%2Frealms%2Fegi.provider
   ```

1. `<urlencoded-issuer-value-with-https-prefix-and-trailing-slash-stripped>.client`
   with the client credentials. For EGI Check-in
   (`aai.egi.eu%2Fauth%2Frealms%2Fegi.client`):

   ```json
   {
     "client_id": "<your client id>",
     "client_secret": "<your secret id>"
   }
   ```

1. `<urlencoded-issuer-value-with-https-prefix-and-trailing-slash-stripped>.conf`
   with any extra configuration for the provider. This may not be needed if all
   your providers are similar. For example to specify the scopes to use for
   Check-in, use a `aai.egi.eu%2Fauth%2Frealms%2Fegi.conf` as follows:

   ```json
   {
     "scope": "openid email profile entitlements",
     "pkce_method": "S256"
   }
   ```

Now add for the providers you support new configuration in Apache to facilitate
the use of the dashboard. This is for a configuration of an `egi.eu` identity
provider with `openid` as protocol:

```ApacheConf
<Location ~ "/v3/auth/OS-FEDERATION/identity_providers/egi.eu/protocols/openid/websso">
        AuthType openid-connect
        # This is your Redirect URI with a new iss=<your idp iss> option added
        OIDCDiscoverURL https://<your keystone endpoint>/v3/auth/OS-FEDERATION/websso/openid/redirect?iss=https%3A%2F%2Faai.egi.eu%2Fauth%2Frealms%2Fegi
        # Ensure that the user is authenticated with the expected iss
        Require claim iss:https://aai.egi.eu/auth/realms/egi
        Require valid-user
</Location>
```

### `mod_auth2` configuration

`mod_auth2` will handle OAuth tokens when users hit your Keystone from API/CLI.
It's available from
[mod_auth2 GitHub repository](https://github.com/OpenIDC/mod_oauth2) and can be
easily configured within your Apache config file by adding `AuthType oauth2` to
the right location. For `egi.eu` identity provider:

```ApacheConf
<Location ~ "/identity/v3/OS-FEDERATION/identity_providers/egi.eu/protocols/openid/auth">
        AuthType oauth2
        OAuth2TargetPass prefix=OIDC-
        OAuth2TokenVerify introspect https://aai.egi.eu/auth/realms/egi/protocol/openid-connect/token/introspect introspect.auth=client_secret_basic&client_id=<your_client_id>&client_secret=<your_client_secret>
        # Require the entitlements scope to be present
        Require oauth2_claim scope~.*entitlements.*
</Location>
```

You should add similar entries for other identity providers that you need to
support.

### Horizon configuration

In your Horizon configuration, set the list of providers and their mappings:

```python
# this is the list that will show up in the dropdown menu
WEBSSO_CHOICES = (
    ("credentials", _("Keystone Credentials")),
    ("egi.eu", _("EGI Check-in")),
    ("other-idp", _("Other IdP")),
)

# this maps the options above to keystone's idps and protocols
WEBSSO_IDP_MAPPING = {
    "egi.eu": ("egi.eu", "openid"),
    "other-idp": ("other-idp.com", "openid")
}
```

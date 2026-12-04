# How to configure SMTP

The SMTP Integrator charm stores the connection details for an outgoing SMTP
relay and shares them with integrated consumer charms. Any configuration change
you apply to `smtp-integrator` propagates automatically to all integrated
consumers.

This guide assumes you have already deployed the `smtp-integrator` charm in your
Juju model. If you haven't deployed it yet, see
[Deploy the SMTP Integrator charm for the first time](../tutorial/getting-started.md).

## Set the required configuration

The `host` option is the **only** configuration required for the charm to reach
an `active`/`idle` state. Without it, the charm stays in `blocked` status with
the message `invalid configuration: host`. All other connection options have
working defaults (`port=25`, `auth_type=none`, `transport_security=none`, and
`skip_ssl_verify=false`).

Set `host` to the hostname or IP address of your outgoing SMTP relay:

```
juju config smtp-integrator host=smtp.example.com
```

Verify that the charm reaches `active`/`idle` status:

```
juju status
```

## Configure port and transport security

By default, the charm configures port `25` with `transport_security=none`. Most
production SMTP relays require an encrypted connection using either `starttls`
or `tls`.

To use STARTTLS (typically on port `587`), run:

```
juju config smtp-integrator port=587 transport_security=starttls
```

To use implicit TLS (typically on port `465`), run:

```
juju config smtp-integrator port=465 transport_security=tls
```

> **Note:** If your SMTP relay uses a self-signed certificate in a testing or
> internal environment, you can disable certificate verification with
> `juju config smtp-integrator skip_ssl_verify=true`. Don't enable this option
> in production.

## Configure authentication

By default, `auth_type` is set to `none`. If your SMTP relay requires
authentication, set `auth_type=plain` along with `user` and a password.

### Use a Juju secret (recommended)

Store the SMTP password in a Juju secret and pass its secret ID to
`password_secret`.

First, create a Juju secret with the required `password` key:

```
juju add-secret smtp-password password=<your-password>
```

This command returns a secret URI in the form `secret:<secret-id>`.

Next, grant `smtp-integrator` access to the secret:

```
juju grant-secret smtp-password smtp-integrator
```

Finally, configure the charm with the authentication details:

```
juju config smtp-integrator \
  auth_type=plain \
  user=<your-username> \
  password_secret=secret:<secret-id>
```

> **Note:** The secret must contain a key named `password`. If the secret doesn't
> exist, isn't granted to the charm, or is missing the `password` key, the charm
> enters `blocked` status.

### Use a plain-text password

If you have consumer charms that use the `smtp-legacy` relation, or you prefer
not to manage a user secret separately, set `password` directly:

```
juju config smtp-integrator \
  auth_type=plain \
  user=<your-username> \
  password=<your-password>
```

If both `password_secret` and `password` are set, `password_secret` takes
precedence.

## Configure email sender and recipients

If your consumer charms use outgoing domain or notification address settings
provided by the relay, configure `domain`, `smtp_sender`, and `recipients`
(as a comma-separated list of email addresses):

```
juju config smtp-integrator \
  domain=example.com \
  smtp_sender=no-reply@example.com \
  recipients="alerts@example.com,ops@example.com"
```

The charm validates `smtp_sender` and each entry in `recipients` as email
addresses and enters `blocked` status if any address is invalid.

## Inspect and reset the configuration

To inspect the current configuration of the charm, run:

```
juju config smtp-integrator
```

To reset any optional setting back to its default value, use `--reset`. For example:

```
juju config smtp-integrator --reset port transport_security
```

## Further reading

This guide covers the most commonly used options. For the full list of
configuration options, types, and default values, see the
[configurations reference](../reference/configurations.md).

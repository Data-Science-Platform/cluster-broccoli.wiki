# Templates

The `meta.json` file is no longer supported. You need to provide a `template.conf` file instead, which uses [HOCON](https://github.com/lightbend/config/blob/master/HOCON.md) syntax instead of JSON. However, JSON is a subset of HOCON so you don't have to change the content of the file, just rename it to `template.conf` and you're good to go.

# Configuration Changes

- `broccoli.auth.session.allowMultiLogin` is now called  
  `broccoli.auth.session.allow-multi-login`
- `broccoli.auth.allowedFailedLogins` is now called  
  `broccoli.auth.allowed-failed-logins`
- `broccol.auth.conf.accounts[].instanceRegex` is now called  
  `broccol.auth.conf.accounts[].instance-regex`
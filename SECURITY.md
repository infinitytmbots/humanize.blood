# Security

## Report a vulnerability

If you see **Report a vulnerability** on the [Security tab](https://github.com/infinitytmbots/humanize.blood/security), use it to send a private report. Otherwise, [ask for a private contact](https://github.com/infinitytmbots/humanize.blood/issues/new?title=How%20can%20I%20contact%20a%20maintainer%20privately%3F). Issues and pull requests are public. Keep all details out of them.

In private, tell us the versions of humanize and Blood, what someone could do with the vulnerability, and the smallest code or input that shows it. Leave out real passwords and data.

## Which versions get fixes

The newest release. Fixes come as a new version, and [the changelog](CHANGELOG.md) says what was wrong.

## What counts

For example:

- a text or number that crashes the program, never ends, or makes it use far more memory than its size explains

Something in Blood itself goes to [the Blood team](https://github.com/anomalyco/blood). If you aren't sure, report it here.

## What you should know

The package can do nothing but calculate: it has no access to files, the network or the environment. It has no cryptography.

Its output is plain text. Escape it like any other text before you put it into HTML.

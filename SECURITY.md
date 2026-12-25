# Security policy

Thank you for helping keep Darona and the sites that run it safe.

## Supported versions

| Version | Supported |
| --- | --- |
| The newest published release (the one installer in this repository) | ✅ |
| Any older release | ❌ Update first: sites on automatic updates move to the newest release by themselves |

## Report a vulnerability privately

Please **do not** open a public issue, discussion or pull request for a security problem.

1. Open the **Security** tab of this repository.
2. Choose **Report a vulnerability**.
3. Tell us:
   - what you found
   - the release
   - the steps to reproduce it
   - what an attacker could do with it

Only you and the maintainers see the report. We answer in the same private thread.

## What happens next

1. We confirm the problem and agree the details with you in the report.
2. We fix it in a new release that is signed by the maintainer. Sites check that signature before they install anything.
3. We publish a GitHub security advisory after the fix ships, and credit you by name if you wish.

## Check what you download

The README lists the SHA-256 of the installer. Compare it before you run the file:

```sh
sha256sum install-*.php
```

## Good-faith research

Test only on an installation you own. Do not access, change or delete other people's data. Do not run denial-of-service tests or social engineering. If you stay within these lines, we will treat your work as welcome research.

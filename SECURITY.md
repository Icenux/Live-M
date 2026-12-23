# Security policy

## Reporting a vulnerability

Please do not report security problems in a public issue.

Use the **Report a vulnerability** button on the repository's **Security** tab. It opens a private report that only the
maintainers can read. Describe what is affected, how to reproduce it and what an attacker could do with it.

You will get an answer within a week. Once the problem is fixed and a release with the fix is out, the report is
published together with credit to you, unless you prefer to stay anonymous.

## Supported versions

Only the latest release gets security fixes. Please check that the problem still exists there before reporting.

## Scope

Live-M is a terminal system monitor. It only reads system information (`/proc`, `/sys`, sensors through psutil), runs
no network service and sends nothing anywhere. The packages install a shared APT source and its signing key. Things
that are in scope include, for example:

- a crafted process name, mount point or sensor label that makes Live-M crash, corrupt the terminal or run code,
- Live-M writing anywhere on the system while it runs,
- the `.deb` maintainer script (`packaging/files/postinst.sh`) changing files other than the Icenux APT source and key,
- a released package or checksum file that does not match what the release workflow built.

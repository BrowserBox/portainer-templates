# BrowserBox for Easypanel

Compose file and Chromium seccomp profile used by the BrowserBox template in the
Easypanel template library. The profile is the same one as in `../browserbox`.
It allows the system calls Chromium's own sandbox needs and keeps Docker's
filter for everything else. The container is not privileged and has no
SYS_ADMIN, and Chromium's sandbox stays on.

Use it through the Easypanel template. Installing by hand: create a Compose
service with a Git source on this repository, root path
`stacks/browserbox-easypanel`, and set `LICENSE_KEY`, `BBX_TEST_AGREEMENT`,
`BBX_HOST_MAIN`, `BBX_HOST_AUDIO`, `BBX_HOST_DOCS` and `BBX_HOST_DEVTOOLS`.

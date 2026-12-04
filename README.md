# selfchat community server downloads

Downloads of **selfchat-community**, the community server: it holds
communities, with their channels, members and messages, for the people in
them. Anyone can run one.

**[Download the latest version](https://github.com/selfchat/community-server-releases/releases/latest)**

Each `community-vX.Y.Z` release has static Linux binaries for x86-64 and
ARM64 (a Raspberry Pi 3 or newer, most NAS boxes and servers), with
checksums, and `docker-compose.yml`.

The Docker image is `ghcr.io/selfchat/community`, for x86-64 and ARM64.

The easiest way to set one up is from the app: **Create a community → Your
own server** shows what to paste on the server. The guide is
**Communities › Run a community server** in selfchat's docs.

## About this repository

selfchat is open source: the community server's source is in
[selfchat/community-server](https://github.com/selfchat/community-server),
and every download here is built from it by
[the release workflow](.github/workflows/release.yml), so each one comes
from a recorded build of public code.

Found a problem? Open an issue in
[selfchat/community-server](https://github.com/selfchat/community-server/issues).

## selfchat's repositories

| Repository | What's in it |
| --- | --- |
| [client](https://github.com/selfchat/client) | The app, for Windows, macOS and Linux |
| [proto](https://github.com/selfchat/proto) | The protocol, shared by the app and every server |
| [mailbox-server](https://github.com/selfchat/mailbox-server) | The mailbox server, which holds your messages while you're offline, and the push relay |
| [community-server](https://github.com/selfchat/community-server) | The community server |
| [gif-relay](https://github.com/selfchat/gif-relay) | The GIF relay |
| [website](https://github.com/selfchat/website) | The landing page and guides |
| [client-releases](https://github.com/selfchat/client-releases), [mailbox-server-releases](https://github.com/selfchat/mailbox-server-releases), [community-server-releases](https://github.com/selfchat/community-server-releases) | Downloads, built from the source by GitHub Actions (you are here) |

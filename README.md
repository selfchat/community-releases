# selfchat community releases

Downloads of **selfchat-community**, the community server: it holds
communities, with their channels, members and messages, for the people in
them. Anyone can run one.

Each `community-vX.Y.Z` release has static Linux binaries for x86-64 and
ARM64 (a Raspberry Pi 3 or newer, most NAS boxes and servers), with
checksums, and `docker-compose.yml`.

The Docker image is `ghcr.io/selfchat/community`, for x86-64 and ARM64.

The easiest way to set one up is from the app: **Create a community → Your
own server** shows what to paste on the server. The guide is
**Communities › Run a community server** in selfchat's docs.

Releases are built here from the selfchat-community source by
[the release workflow](.github/workflows/release.yml). The mailbox
server's downloads are in
[selfchat/mailbox-server-releases](https://github.com/selfchat/mailbox-server-releases), and
the app's in [selfchat/client-releases](https://github.com/selfchat/client-releases).

# Gears.Connectors.WebDav

Use folders on WebDAV servers, such as Nextcloud, ownCloud, Synology and Apache, as connected storage in Gears.

This is the WebDAV connector for Gears, a self-hosted low-code builder for data-driven applications.
It ships with Gears, so there's nothing to install.

> Early and actively evolving, so it may change. It targets `net10.0`.

## What it adds

- **Storage:** a folder on a WebDAV server.
- **Folder picker:** choose the folder from a list.

## Credentials

Add one to the project's Vault:

| Credential | Description |
| --- | --- |
| **WebDAV password** | A user name and password on the server. For Nextcloud, use an app password. |
| **WebDAV token** | A token the server takes as `Authorization: Bearer`. |

## Building from source

```bash
dotnet build
dotnet test --project tests/Gears.Connectors.WebDav.Tests
```

Some tests start a server in Docker, and are skipped without it.

It's built on [Gears.Core](https://github.com/TernaryTech-io/Gears.Core), at the version `GearsCoreVersion` sets in
`Directory.Packages.props`.

## License

[Mozilla Public License 2.0](https://github.com/TernaryTech-io/Gears.Connectors.WebDav/blob/main/LICENSE). Dependencies keep their own licenses.

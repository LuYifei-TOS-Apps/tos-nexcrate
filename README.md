# NexCrate for TOS 7

NexCrate manages local movies, series and music. This package uses upstream NexCrate 1.10.1 on x86_64 and aarch64.

Open NexCrate from App Center or visit `http://NAS:19161`. Create the first operator account on a trusted LAN before allowing other users to reach the port. In the application, select a directory under `/media` as a library destination. Put only media you intend this installation to manage under the mount shown at `/media` in Docker Manager.

The service runs as UID and GID 1000. The `/data` mount holds its database, keys, logs and backups. The separate `/media` mount holds media files. Keep backups of both as appropriate, including the signing material under `/data`. Use a TLS proxy for remote access, and configure its public URL and trusted proxy settings.

[Privacy policy](PRIVACY.md) · [Upstream documentation and license](https://github.com/DerKezorm/nexcrate)

# Call of Duty: United Offensive server egg

Run the original **CoD:UO 1.51b Linux dedicated server** on Calagopus or Pterodactyl. The panel starts `coduo_lnxded` directly and provides the live game console. The installer fetches the game files from LinuxGSM and verifies the archive before extraction. The repository contains the egg and setup instructions only.

[Download the importable egg](https://raw.githubusercontent.com/YoungCR/coduo-egg/main/egg-coduo.json)

## Install on Calagopus or Pterodactyl

1. Use a Linux x86-64 Wings node with 32-bit x86 execution enabled. Allow at least **5 GiB of disk** for installation. The compressed download and extracted files occupy roughly 2 GiB each. Use with a licensed copy of Call of Duty and the United Offensive expansion.
2. In the admin panel, open **Nests**, choose or create a nest, and import `egg-coduo.json`. On Calagopus you can also paste the raw download URL into the egg import dialog.
3. Create a server with this egg and its default Docker image. Assign a primary UDP port and open it on the host firewall. Game traffic and queries share this allocation. The original game defaults to **28960/UDP**.
4. Start the server after installation. Open the **United Offensive multiplayer** client console and enter `/connect HOST:PORT` using the node's public address and allocated port.

## Configure and operate

| Setting | Where to change it | Default |
| --- | --- | --- |
| Player slots | Panel startup settings | `20` |
| Starting map | Panel startup settings | `mp_cassino` |
| Hostname and game type | `uo/server.cfg` | `Call of Duty: United Offensive`, `tdm` |
| Map rotation | `sv_mapRotation` in `uo/server.cfg` | Cassino and Foy |
| Game port | Primary panel allocation | `28960/udp` suggested |

Restart after editing startup settings. Use `status` in the panel console to see the active map and connected players, or `map_rotate` to advance the rotation. The panel's Stop action sends `quit`.

Reinstalling refreshes files shipped in the upstream game archive and preserves `uo/server.cfg`. Keep custom settings in that file and back up modified stock assets before reinstalling.

## Runtime and sources

The runtime image supplies the 32-bit glibc loader. The installer extracts the legacy GCC 3 C++ library from a pinned revision of georou's archive into the server's private `lib/` directory. Calagopus manages the game process. Georou's SELinux policy and systemd unit target a standalone CentOS 7 host. This egg uses the node's existing container policy.

- [LinuxGSM installation and ports](https://linuxgsm.com/servers/coduoserver/#docker)
- [LinuxGSM server archive selection](https://github.com/GameServerManagers/LinuxGSM/blob/98be8a9808465f9ad7b8329344704e8808d834c3/lgsm/modules/install_server_files.sh)
- [georou's library archive and SELinux deployment notes](https://github.com/georou/coduo-selinux/tree/07f5bbba2537c7f7b9e456f93470d18c41658659)
- [Pterodactyl Bookworm runtime image](https://github.com/pterodactyl/yolks/tree/master/games/source_bookworm)

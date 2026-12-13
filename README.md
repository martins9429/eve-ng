<h1 align="center">Eve Ng - Virtual Network Lab Emulator on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6f42c1?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Eve Ng - network emulator, virtual lab, multi-vendor topology, self-hosted</i></p>

<p align="center"><img src="./assets/cover.png" alt="Eve Ng on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Install in One Click</h2>

<p align="center">
  <a href="https://martins9429.github.io/eve-ng/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Eve Ng

Eve Ng is a self-hosted network emulator from the EVE-NG project for building virtual network labs. It runs multi-vendor device images, lets you design topologies in a browser, and share labs with others, while Windows users connect through the web client.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | 4 cores with VT-x/AMD-V | 8 cores or more |
| RAM | 8 GB | 32 GB or more |
| Network | 1 GbE NIC | 1 GbE or faster, dedicated lab NIC |
| Storage | 60 GB SSD | 500 GB SSD or larger for images |
| Client | Browser with HTML5 support | Latest Chrome or Edge, 16 GB RAM on client |

## Recipes

### Recipe 1: Import a device image into a lab

Load a supported vendor image so its nodes appear in the topology palette.

1. Copy the image files into the matching folder under `/opt/unetlab/addons/qemu/` on the server.
2. Open the Eve Ng web interface and log in as admin.
3. Go to **Management > Images** and verify the new image is listed.
4. Run `/opt/unetlab/wrappers/unl_wrapper -a fixpermissions` to correct file ownership.

**Gotcha:** An image in the wrong folder name pattern will not register, so match the vendor prefix exactly as documented.

### Recipe 2: Build a two-router topology and start it

Create a small point-to-point lab to test routing between two devices.

1. Click **Add an object** and drag two router nodes onto the workspace.
2. Use the connector tool to draw a link between the two nodes and pick an interface type.
3. Click **Save** and name the lab, then press **Start all nodes**.
4. Open each node in a console window and confirm interface and routing config.

**Gotcha:** Starting nodes before interfaces are linked leaves them isolated with no connectivity.

### Recipe 3: Open a node console from Windows

Attach to a running device from a Windows browser session.

1. Click the running node in the topology and choose **Console**.
2. Allow the browser pop-up so the HTML5 console window opens.
3. If prompted, accept the self-signed certificate for the lab host.
4. Log in to the device CLI inside the console tab.

**Gotcha:** A blocked pop-up window makes the console appear to do nothing, so allow pop-ups for the server address.
​
### Recipe 4: Export a lab and hand it to a colleague

Package a finished topology so another Eve Ng user can run it.

1. In the lab list, select the lab and choose **Export** from the action menu.
2. Save the generated archive to a local folder on Windows.
3. Send the archive to your colleague, who imports it via **File > Import**.
4. Confirm that both sides have the same device images installed.

**Gotcha:** Missing images on the receiving server cause nodes to show as unsupported after import.

### Recipe 5: Add a Windows or Linux host to a lab

Connect a host VM to your virtual topology for end-to-end testing.

1. Add a host node from the palette and attach it to the target switch.
2. Boot the node and wait for the guest to obtain an address via DHCP.
3. Test reachability to a router or server in the same lab.
4. Adjust interface binding under the node settings if traffic fails.

**Gotcha:** Host nodes need enough server RAM allocated, or several at once will exhaust the host.

### Recipe 6: Back up labs and images before an upgrade

Preserve topologies and device images safely.

1. Export each active lab from the lab list to a folder outside the server.
2. Archive `/opt/unetlab/addons/` to external storage.
3. Snapshot the server VM or disk before applying the upgrade.
4. Restore the addons archive and re-run the permissions fixer afterward.

**Gotcha:** Images are not included in lab exports, so back them up separately or they are lost.

## FAQ

### How many nodes can I run at once?

It depends on server RAM and CPU. Small labs with a handful of routers run on a modest VM, while dense topologies need more memory per device image.

### Can I connect Eve Ng to a physical network?

Yes. Bridge a lab interface to a physical NIC on the server, then attach a virtual node to it so traffic reaches real devices.

### Does the Windows client need anything installed?

No. Windows users work entirely through a browser; the emulator and images run on the self-hosted server.
​
### How do I reset a forgotten admin password?

Access the server console and use the bundled password reset script, then log in with the new credentials.

## Notes

Eve Ng refers to the EVE-NG network emulator and its community edition. Vendor device images remain the property of their respective owners and require valid licensing. Windows is a trademark of Microsoft Corporation.

<!-- m:3797876296 -->


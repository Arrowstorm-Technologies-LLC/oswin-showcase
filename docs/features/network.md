# Network, hosting and devices

Everything OSWIN exposes lives on a private, encrypted mesh network: the phone, the watch, the desk, the server and a
few special-purpose nodes reach each other without opening anything to the public internet.

## Private-network reach

- **Every device is a node.** The phone app and the watch app each hold their own identity on the private network
  (the watch embeds its own node in-process), so neither needs the other, and the server is reachable from anywhere
  without a public port.
- **Device keys and handover.** New phones and watches are enrolled with a one-time code or a matching number and a
  fingerprint; a lost or replaced device is revoked and handed over in a guided flow (see [Approvals](approvals.md)).

## Guests

- **Guest tenancy.** A guest gets a gateway into their own engine, running as its own system user, deny by default,
  revocable and wipeable. Guests have their own chat, persona and memory, and cannot see or approve the owner's work.
- **QR onboarding.** The owner approves an invite with a fingerprint; the guest scans a signed, short-lived QR code,
  accepts the agreement, joins the private network with a single-use join key, creates their own key and signs in to
  their own engine. The desktop path is live and the phone path is merged, awaiting release.

## Hosting on the server

- **VPN exit node.** One exit for the household, moved between cities and countries on request (by voice, CLI or the
  phone's picker), with a kill switch.
- **Game host.** Low-latency game streaming to other devices, and a retro-game netplay host with its own lobby, on
  pinned CPU cores so it does not fight the AI workloads.
- **File routes.** A private network share with a quiet notice on the phone, and a peer-to-peer file route between
  devices; the CLI prints which route a file took.

## The field stick (experimental)

A USB stick that carries its own private-network node, for reaching OSWIN from a machine that is not enrolled. What it
may do is split into tiers, and anything above the lowest tier needs a check on the owner's phone first. A macOS build
is verified in CI.

## Parked on purpose

Location features on the watch (blocked on a security review) and further voiceprint tiers are designed and parked.

## On film

[![Move the VPN exit from any screen](../../media/reels/posters/f-network.jpg)](../../media/reels/ecosystem-dense.mp4)

- [dense cut](../../media/reels/ecosystem-dense.mp4) at 6:15: the VPN exit moved from the terminal, with the phone picker and the watch tile following; 6:25: files landing on the share with the phone's notice.
- [first cut](../../media/reels/ecosystem-first-cut.mp4) at 1:08: the VPN exit picker on the phone.
- Not filmed: guests and QR onboarding, the game host, the field stick.

All reels and their chapters: [Reels](../reels.md).

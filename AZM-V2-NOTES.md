# azm v2 — what changed and how to go live

All Aramco Farewell features are now in azm. Backend: branch `azm-v2` in UDC2025-Backend. Frontend: branch `azm-v2` in this repo.

## 1. Database (run once)
Run `Scripts/CreateAZM.sql` (in UDC2025-Backend) on `UDCGameDB`.
It creates new `azmInvite*` tables and the three tier groups: Deputy Governor, Guest and Students.
The old `dbo.azmUser` table and the Aramco tables are not touched.

## 2. API (Azure)
- Check the new `"AZM"` section in `appsettings.json`. The Graph details were copied from the old azm `InvitationEmail` section (sender `info@azm.edu.sa`), so change them there if needed.
- Apple Wallet reuses the Aramco certificate and pass type (`PassAssets/AramcoFarewell/...`).
- Build in Visual Studio (I could not compile here), then publish as usual.
- New base path: `/api/AZM/...`. The old `/api/Users/...` still works unchanged.

## 3. Website (PHP server)
Upload the contents of `ASSET/` to `https://azm-edu-invitation.com/azm/`, including the new `assets/` folder.
No server code or rewrite rules are needed. Wallet and E-badge files come straight from the API.

| Page | Who |
|---|---|
| `dashboard.html` | Staff: guests, groups (tiers), sending, downloads, export |
| `scanner.html` | Door check-in and Mark as Seated |
| `checkins.html` | Live check-ins (after Go live) |
| `seats.html` | Seating plan (password `1234`, starts empty) |
| `report.html` | Client report and decline report |
| `emailInvite.html` | Web view of the invitation (Accept / Decline) |
| `rsvp.html` | Accept/decline confirmation, decline reasons, QR, E-badge, Wallet |
| `ebadge.html?id=` | E-badge page (the RSVP QR points here) |
| `directRsvp.html` | RSVP by name and email without an invite |
| `confirmAccept.html` | Web view of the acceptance email |
| `azm-RSPV.html` | Old link: now forwards to `emailInvite.html` |

## Emails
- Invite: tier wording (Deputy Governor / Guest / Students), Accept and Decline buttons, and the guest's personalised invite PDF attached.
- Accepted: thank-you, event details, QR, Download E-Badge, Add to Apple Wallet, location.
- Declined: short "sorry you can't make it" note with a link to change the response.
- Reminder and final reminder: as before (final reminder only for Guests and Students).

## Placeholders to replace later
- E-badge background: `PassAssets/AZM/badge-bg.png` (804×1436; the name sits at y≈316 and the QR is centred).
- Invite card artwork: `Attachments/AZMInviteAssets/v9/*.jpg`.
- Wallet pass icon and logo: `PassAssets/AZM/icon*.png`, `logo*.png`.
- Event date, time and venue are still 26 July 2026, 09:30, King Saud University. They appear in the templates, the wallet pass, the badge and the pages.

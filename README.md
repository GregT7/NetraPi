# NetraPi

Raspberry Pi dashcam that classifies stop-sign encounters (complete stop, rolling stop, run-through) on a Coral USB TPU, uploads clips to S3, and shows them on a public site.

**Site:** [netrapi.vercel.app](https://netrapi.vercel.app)

## Constraints

- Budget: **$476.29** in the car, **$722.37** purchased in total, under the **$1,000** limit
- Vehicle: **2010 Mazda3** — reversible mounts, portable-battery power only (no 12V tap)
- Must stay **legal and safe** on public roads

<details>
<summary>Budget line items</summary>

Final is the installed build. Dev is bench gear. Deprecated was replaced. Unused was bought and not installed. Source: [`project_management/specs/budget.xlsx`](project_management/specs/budget.xlsx).

**Final — $476.29**

| Item | Cost |
| --- | ---: |
| RasTech Raspberry Pi 5 Kit 8 GB w/ 27W PD Power Supply | $102.99 |
| Coral USB Accelerator | $88.79 |
| Portable Power Bank with AC Outlet | $79.99 |
| USB-C SD Card Reader | $33.27 |
| Arducam 8MP 1080P USB Camera Module | $32.46 |
| CanvaKit Pi 5 Case for Raspberry Pi | $19.99 |
| GeekPi Case | $18.39 |
| 3M Dual Lock Reclosable Fastener SJ3560 250 Clear, 1 in x 4 Ft | $14.95 |
| Dual Lock Heavy Duty Mounting Tape | $13.99 |
| Miracase Car Vent Phone Holder | $12.99 |
| Active USB Extension Cord (12 ft) | $9.99 |
| Small 12x12 Stop Sign | $9.30 |
| M2 Self-tapping Screws Kit | $8.49 |
| Adhesive Cable Clips | $6.99 |
| Breadboard jumper wires | $6.98 |
| AUTOBOXCLUB Heavy Duty EZ Pass Mounting Strips w/ Adhesive (8 pcs) | $6.25 |
| Piezo buzzers | $6.48 |
| Isopropyl Alcohol | $4.00 |

**Dev — $142.95**

| Item | Cost |
| --- | ---: |
| Sceptre 20” 1600x900 75Hz LED Monitor | $57.97 |
| Official Keyboard & Mouse Pack for Raspberry Pi | $36.99 |
| Guermok video capture card | $27.05 |
| CanaKit Raspberry Pi 4 Micro HDMI Cable 6 feet (2 pack) | $14.95 |
| Auto Trim Removal Kit | $5.99 |

**Deprecated — $76.65**

| Item | Cost |
| --- | ---: |
| Raspberry Pi Camera Module 3 | $47.69 |
| Low profile suction mount | $12.98 |
| Arducam for Raspberry Pi Camera Module with Case | $9.99 |
| TRIWONDER Tie Down Straps | $5.99 |

**Unused — $26.48**

| Item | Cost |
| --- | ---: |
| 6FT USB-C to USB-C Cord | $13.99 |
| Zip ties | $12.49 |

</details>

## Specs

- Requirements: [`project_management/specs/mvs.md`](project_management/specs/mvs.md)
- Tests: [`project_management/specs/test.md`](project_management/specs/test.md)

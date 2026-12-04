# 0001: Flag-Type Outgoing-Mail Signal Device for Japanese Homes, and Pickup Along the Delivery Route

- **ID**: 0001
- **Published**: 2026-12-01
- **Conceived**: 2026-11-30
- **Fields**: Mailboxes (IPC A47G 29/12, especially 29/121 signalling devices) / operating methods for postal collection and delivery
- **License**: [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) (public domain)
- **日本語**: [README.md](./README.md) / **简体中文**: [README_CN.md](./README_CN.md)

> This document is a defensive publication. Its purpose is to place the technical concepts below into the public domain as prior art. Anyone may make, sell, modify, and use them freely without permission or attribution. Examiners and applicants may cite every configuration, method, and variant described here as prior art.

## Representative drawing

![Representative drawing](./figure.svg)

FIG. 1: outgoing-mail signal device 1 mounted on gatepost 40. Outgoing box 20 is attached above incoming mailbox 30, and flag 10 swings out toward the road. Solid: raised (mail to send). Dashed: lowered (nothing to send). FIG. 2: delivery vehicle 50 drives delivery route 51 and stops only at houses with a raised flag. Street postbox 60, which used to need its own collection round, is visited less often or removed.

## Summary

Each house gets a small "outgoing box" and a "flag". The carrier checks the flags while already on the delivery round and picks up outgoing mail. The flag is a one-bit shared register under a simple rule: only the resident may set it, and only the carrier may clear it. Under this rule a single flag carries both the "mail to send" signal and the "picked up" acknowledgement. No power, network, or app is used.

## Background

Japanese street postboxes are emptied by hand every day whether or not anything was posted, while many of them are barely used.

- There were 175,145 postboxes in Japan (end of March 2023). Of these, 6,793 (3.9%) averaged 0–1 items per month and 43,940 (25.1%) averaged 30 items or fewer per month ([Japan Post, "Current status of postboxes"](https://www.soumu.go.jp/main_content/000893688.pdf)).
- Japan Post says IoT-based collection efficiency is needed to sustain universal service in depopulated areas, but cites equipment investment cost as an obstacle ([Japan Post, "Study on possible uses of postboxes"](https://www.soumu.go.jp/main_content/000893689.pdf)).
- In depopulated areas the delivery vehicle passes almost every house nearly every day, so the postbox round and the delivery round appear to cover the same area twice (the proposer's estimate).

## Problems addressed

1. Eliminate wasted rounds to empty postboxes.
2. Let residents without cars still send mail even after postboxes are removed.
3. Do this with no power, no network, and no app.

## Difference from prior art

Signalling outgoing mail with a flag has been public in the United States for over 100 years. What is new here is adapting it to Japanese housing (locked mailboxes, door slots, mailboxes built into gateposts) and a collection method that replaces postbox rounds.

| Prior art | Content | Difference from this publication |
| :--- | :--- | :--- |
| [US Joroleman mailbox (1915)](https://99percentinvisible.org/article/open-source-icon-rural-americas-classic-metal-mailbox-with-flag-design/) | Roadside box on a post with a red flag, spread without patent restrictions | Assumes the carrier opens the box from the vehicle. Does not fit Japan's locked mailboxes or door slots |
| [US795239 (1905)](https://patents.google.com/patent/US795239) | Opening the lid raises the flag automatically, and it stays up until the person who takes out the mail lowers it by hand | Automatic flag raising linked to the lid is itself known (including the first half of V3 here). Does not cover a separate Japanese-style outgoing box, a carrier-only lowering rule, or a collection method |
| [US2905378](https://patents.google.com/patent/US2905378) | Auxiliary flag telling the resident that mail was delivered | Opposite direction (carrier to resident) |
| [US4805834 (1989)](https://patents.google.com/patent/US4805834) | Flag raised automatically by opening the lid on delivery | Opposite direction. Not an outgoing-mail signal |
| [Japan Post IoT postbox study (2023)](https://www.soumu.go.jp/main_content/000893689.pdf) | Sensors or cameras on postboxes to see posting status | Needs power and network. The posting point is still the postbox |
| [Home IoT mailboxes](https://internet.watch.impress.co.jp/docs/yajiuma/1452617.html) | Detect delivered mail and notify the resident's phone | Notification on the receiving side. Not used for collection |

As far as the proposer could find, there is no system or product in Japan that collects mail from each house's mailbox as a posting point.

## Configuration

### State transitions

| Current state | Who acts | Action | Next state | Meaning |
| :--- | :--- | :--- | :--- | :--- |
| Lowered | Resident | Puts a letter in the outgoing box and raises the flag | Raised | Mail to send |
| Raised | Carrier | Collects from the outgoing box and lowers the flag | Lowered | Picked up |
| Lowered | Carrier | Does nothing (does not stop) | Lowered | Nothing to send |

Operating rules:

- The flag is a hint; the truth is what is in the box. If the flag is raised, the carrier always opens the box to check.
- Flags are read only in passing on the delivery route. The route is never changed just to read flags.
- In areas collected this way, rounds to street postboxes 60 are reduced or the postboxes are removed.

### Device

Japanese mailboxes are locked on the resident's side, and the carrier can use only the slot. So a small outgoing box (outgoing-item compartment) 20, separate from incoming mailbox 30, is provided and combined with flag (indicator) 10 to form outgoing-mail signal device 1. This is the main change from the US design.

- **Flag 10**: swings between two positions on pivot 11. Detent 12 makes both positions stable so wind and vibration do not switch it. The flag face is retroreflective 13 so headlights pick it up at night and in rain. Raised, it is visible from both directions along the road. Lowered, it folds against the box and is nearly invisible from the road.
- **Outgoing box 20**: from the resident's side, items can only be put in through slot 21. Items are taken out through carrier-side door 22, locked by lock 23 with a key held by the carrier (or left unlocked). Window 24 shows from outside whether anything is inside.

### Mounting by mailbox type

| Mailbox type | Placement of flag and outgoing box |
| :--- | :--- |
| Built into gatepost or wall | Outgoing box mounted above the slot, flag swinging out toward the road |
| Front-door slot | The door is far from the road, so the flag and outgoing box are mounted together as a separate unit on a gatepost or fence at the property line |
| Wall-mounted or free-standing | Flag on the side of the box (close to the US design), outgoing box stacked on top |
| Apartment buildings | See variant V1 |

### Visibility, weather resistance, durability

- Use metal paint or pigment-based material whose red resists UV fading. Fading is signal degradation.
- Pivot 11 is shaped so water does not collect and uses resin bushings, to prevent freezing.
- In snowy areas, mount the flag above expected snow depth, or have it swing sideways instead of up.
- Design life is about 15,000 cycles (2 per day × 20 years).

### Tampering

| Tampering | Result | Countermeasure |
| :--- | :--- | :--- |
| Someone raises the flag | Carrier makes a wasted stop | Harm is small; no countermeasure |
| Someone lowers the flag | Mail is not collected and the resident believes it was | Window 24 lets the resident check from outside. The linkage in V3 also helps |
| Someone takes the contents | Mail theft | Box allows insertion only; removal needs the carrier's key |

## Variants

All of the following are within the scope of this publication and may be combined freely.

**V1. Apartment buildings**
One shared outgoing box near the entrance or bank of mailboxes, with a single flag, or a panel of small numbered indicator tabs, one per unit. A building manager or parcel-locker operator may hold the key.

**V2. Locking options**
(a) locked with the carrier's key, (b) unlocked, (c) combination or common key, (d) a drop chute where inserted items fall into a lower chamber that cannot be reached from above. All are included.

**V3. Mechanical linkage between insertion, collection, and flag**
Pushing open the flap of slot 21 raises flag 10 automatically through a linkage (a flag raised by opening the lid is itself known from US795239). Opening door 22 or turning lock 23 lowers flag 10 automatically. This removes forgotten raising by the resident and forgotten lowering by the carrier. If a third party lowers only the flag by hand, the contents stay in the box until the door is opened, so together with window 24 misunderstandings are avoided.

**V4. Two or more bits**
A second flag (different color or shape) signals another request, such as "parcel pickup", "please bring stamps or postcards to buy", or "please check in on me". A rotating color plate may show three or more states.

**V5. Indicators other than flags**
Any bistable, unpowered indicator may be used: a reflector, a rotating color plate, a pull-out tag, a magnetic plate, and so on.

**V6. Battery-free machine reading**
A passive RFID tag or retroreflective code that is exposed or covered depending on flag position is read on the move by a reader or camera on delivery vehicle 50. Image recognition may detect raised flags automatically and tell the driver where to stop.

**V7. With sensors and communication**
A magnetic switch and low-power radio on the flag put only houses with raised flags on the route (for areas where the carrier does not pass every house on days with no delivery).

**V8. Logging**
The carrier records flag states on terminal 70, giving per-area posting demand data, which is used to decide removal, retention, or collection frequency of postboxes.

**V9. Other collectors**
The collector need not be a postal carrier. Newspaper deliverers, co-op or mobile-shop vans, parcel carriers, garbage collection, community buses, or anyone else who passes each house daily or nearly daily may collect and hand items to the post office. The same device may request pickup of non-postal items (returns, items sold online).

**V10. Postage and special services**
Postage is prepaid with stamps, and underpaid items are handled as for postbox posting. Special services such as registered mail are excluded, or requested via the second flag in V4 so the carrier accepts them in person.

## Method (collection method)

1. The resident puts mail in outgoing box 20 and raises flag 10 (automatically in V3).
2. While driving delivery route 51 anyway, the carrier reads the state of flag 10 at each house on the route.
3. At houses with a raised flag, the carrier stops, collects from outgoing box 20, and lowers flag 10.
4. At houses with a lowered flag, the carrier does not stop.
5. In areas collected this way, rounds to street postboxes 60 are reduced or the postboxes are removed.

## Effects

- **No wasted rounds**: collection is folded into the delivery route, cutting distance driven just for postboxes.
- **Posting points remain**: even with postboxes removed, every house becomes a posting point. Residents without cars are better off than today.
- **No explanation needed**: raised means mail to send, lowered means it was picked up. Works for people who cannot read, or do not read Japanese.
- **No power, network, or app**: no battery changes, no data contract, no smartphone. Cost is just the box and flag parts.

## Disclosed technical features (scope of this defensive publication)

Each of the following is intended to be disclosed both on its own and in any combination.

**Device**

1. An outgoing-mail signal device mounted on a house's mailbox, gatepost, wall, or fence, having a bistable indicator that the resident manually sets to a first state (mail to send) and the carrier manually returns to a second state (nothing to send), and an outgoing-item compartment from which the carrier can remove contents from outside the house.
2. The device of 1, where the indicator has no power source and is placed where it can be seen from the road.
3. The device of 1, where the indicator and compartment are separate from the incoming mailbox and mounted at the property line.
4. The device of 1, where the compartment is partitioned from the locked incoming compartment and allows only insertion from the resident's side.
5. The device of 1, where the indicator is made bistable by a detent so wind and vibration do not change its state.
6. The device of 1, where the indicator's pivot has a shape or material that prevents freezing.
7. The device of 1, where the indicator's visible face is retroreflective.
8. The device of 1, where the compartment has a window showing from outside whether anything is inside.
9. The device of 1, with a second indicator showing another request, such as parcel pickup.
10. The device of 1, with an added sensor that detects and transmits the indicator state.
11. The device of 1, where the indicator moves to the first state in conjunction with opening the insertion slot, and to the second state in conjunction with operating the removal door or lock (V3).
12. The device of 1, with a battery-free tag or code whose readability changes with the indicator state (V6).
13. The device of 1, installed in the shared area of an apartment building, with a shared compartment and a single indicator or one indicator per unit (V1).

**Method**

14. A collection method in which a carrier on a delivery route reads the indicator state at each house on the route, collects items at houses in the first state, and returns the indicator to the second state, thereby replacing or reducing postbox collection rounds.
15. The method of 14, applied only in areas where the carrier passes each house even on days with no delivery.
16. The method of 14, where the carrier records indicator states on a terminal to obtain posting demand data, used to decide removal, retention, or collection frequency of postboxes.
17. The method of 14, offered as a substitute posting means in areas where postboxes have been removed.
18. The method of 14, where a vehicle-mounted camera or reader reads indicator states automatically while driving (V6).
19. The method of 14, where the collector is not a postal carrier but another party that regularly passes each house (V9).

## Open questions

What remains is regulatory and operational, not technical.

- [ ] Whether, under Japan Post's domestic terms of service, pickup from a house's outgoing box counts as "posting"
- [ ] Carrier authority to open boxes on private property, and key management
- [ ] Whether underpaid items can be handled the same as for postboxes
- [ ] How many areas have carriers passing every house even on days with no delivery
- [ ] Whether special services such as registered mail are excluded

## Reference numerals

| No. | Element |
| :--- | :--- |
| 1 | Outgoing-mail signal device |
| 10 | Flag (indicator) |
| 11 | Pivot |
| 12 | Detent |
| 13 | Retroreflective face |
| 20 | Outgoing box (outgoing-item compartment) |
| 21 | Insertion slot |
| 22 | Removal door |
| 23 | Lock |
| 24 | Window |
| 30 | Incoming mailbox |
| 40 | Gatepost |
| 50 | Delivery vehicle |
| 51 | Delivery route |
| 60 | Street postbox |
| 70 | Terminal |

## Sources

- [Japan Post, "Current status of postboxes", July 2023 (Japanese)](https://www.soumu.go.jp/main_content/000893688.pdf)
- [Japan Post, "Study on possible uses of postboxes", July 2023 (Japanese)](https://www.soumu.go.jp/main_content/000893689.pdf)
- [99% Invisible: Open-Source Icon — Rural America's Classic Metal Mailbox-with-Flag Design](https://99percentinvisible.org/article/open-source-icon-rural-americas-classic-metal-mailbox-with-flag-design/)
- [Smithsonian National Postal Museum: From Curiosity to Necessity](https://postalmuseum.si.edu/exhibition/bringing-the-world-home/from-curiosity-to-necessity)
- [US795239A Mail-box signal](https://patents.google.com/patent/US795239)
- [US2905378A Rural mailbox signal](https://patents.google.com/patent/US2905378)
- [US4805834 Mailbox signal flag](https://patents.google.com/patent/US4805834)
- [INTERNET Watch: IoT mailbox kit (Japanese)](https://internet.watch.impress.co.jp/docs/yajiuma/1452617.html)

## License

This document is dedicated to the public domain under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/).

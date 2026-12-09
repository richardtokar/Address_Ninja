# Network Address Ninja

A quick sorting game where students decide whether a string is a valid IPv4 address, IPv6 address, MAC address, or none of the above.

**[▶ Play it live](https://richardtokar.github.io/Address_Ninja/)** · No install, no login — runs in any modern browser.

![Screenshot of Network Address Ninja](.github/screenshot.png)

## What students do

- Classify 15 address cards per round into one of four bins: **IPv4**, **IPv6**, **MAC**, or **Invalid**. Each round mixes 4 IPv4, 4 IPv6, 3 MAC, and 4 invalid addresses in random order.
- Drag the card onto a bin, or tap the card and then tap a bin (works well on phones and Chromebooks). Keyboard players can use the arrow keys to pick a bin and Enter to select and submit.
- Work through realistic variety: IPv6 with and without `::` compression, and MAC addresses in colon (`AA:BB:...`), dash (`AA-BB-...`), and dotted (`AABB.CCDD.EEFF`) formats.
- Spot the traps in the invalid cards: octets above 255, the wrong number of octets or groups, more than one `::`, and "hex" that uses letters past F (like `EEGG` or `B00K`).
- Read a short explanation after every answer that states the rule behind the correct bin, then the game moves to the next card.
- See a running score out of 15 and a final score at the end, then start a new round with fresh addresses.

## Learning objectives

- Students will be able to tell IPv4, IPv6, and MAC addresses apart by their format.
- Students will be able to explain why an IPv4 address is invalid (an octet above 255 or the wrong number of octets).
- Students will be able to recognize valid IPv6 shorthand and know that `::` can appear only once.
- Students will be able to identify valid hexadecimal characters (0–9, A–F) in IPv6 and MAC addresses.

## Exam alignment

- **CompTIA Network+ (N10-009):** 1.0 Networking Concepts
- **CompTIA A+ Core 1 (220-1201):** 2.0 Networking

## Using it in class

- **Time:** one round takes about 3–5 minutes, so it fits easily as a bell-ringer or a two-round warm-up.
- **Warm-up:** run it right after introducing IPv6 or MAC addresses. The invalid cards make a good discussion starter ("Why is `2001:db8::1::1` wrong?").
- **Exit ticket:** have students play one round and record their final score out of 15 on the exit slip.
- **Checking completion:** the game does not save scores or issue a code. Have students show you the "Round complete" screen or take a screenshot of their final score.
- **Station idea:** pair it with a cable or NIC station so students find a real MAC address with `ipconfig /all` and then practice sorting formats here.

## Run it locally

```bash
git clone https://github.com/richardtokar/Address_Ninja.git
cd Address_Ninja
# then open index.html in any modern browser
```

## License

Released under the [MIT License](LICENSE). © 2026 Richard Tokar. Teachers: feel free to use and adapt it with your classes.

## About

Built by [Richard Tokar](https://richardtokar.us), Computer Technology teacher at OCM BOCES.

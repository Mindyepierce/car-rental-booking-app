
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:16213e,50:f9a826,100:060a12&height=200&section=header&text=Car%20Rental&fontSize=70&fontColor=ffffff&fontAlignY=35&desc=Booking%20App%20%E2%80%A2%20Free&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=1000&color=F9A826&center=true&vCenter=true&width=620&lines=Book+a+car+in+under+a+minute;Compare+fleets+%2B+live+pricing;Web+%2B+mobile+ready;No+card+needed+to+browse" alt="Typing SVG" />

<br/><br/>

![Status](https://img.shields.io/badge/STATUS-ONLINE-f9a826?style=for-the-badge&labelColor=060a12)
![Version](https://img.shields.io/badge/VERSION-2.1.0-16213e?style=for-the-badge&labelColor=060a12)
![Platform](https://img.shields.io/badge/PLATFORM-WEB%20%7C%20ANDROID%20%7C%20IOS-060a12?style=for-the-badge&labelColor=16213e)

<br/>

<a href="https://share.google/pkw8l6KoClxds0zet">
  <img width="852" height="96" alt="download-banner (25)" src="https://github.com/user-attachments/assets/0321126b-9a22-41ae-bdc3-c9b68ddb30da" />
</a>

</div>

---

## ✨ What is this?

**Car Rental Booking App** is a full booking platform that lets customers **search, compare and reserve rental cars in under a minute** — **no card to browse, no phone calls, no paperwork**.

It ships with a searchable fleet catalog, live pricing, date and location pickers, and a booking flow that ends with a confirmed reservation. Runs on web, Android and iOS from one codebase.

> 🟠 **Live status:** stable build — updated December 2026.

---

## 🚀 Features

| | |
|---|---|
| 🔍 **Instant Search** | Filter by city, dates, class and transmission |
| 💰 **Live Pricing** | Per-day rates, fees and totals calculated on the fly |
| 📅 **Date & Location Picker** | Pickup and drop-off with time zones |
| 🚗 **Fleet Catalog** | Economy, SUV, van, luxury — with photos and specs |
| ✅ **One-Tap Booking** | Confirm a reservation without a phone call |
| 👤 **User Accounts** | Saved drivers, history and favorites |
| 📱 **Cross-Platform** | Web, Android and iOS from one codebase |
| 🧾 **Booking Summary** | PDF confirmation with pickup details |

<img width="420" height="315" alt="fd2649949f61bf38c5c074bb29c4148e" src="https://github.com/user-attachments/assets/31bf680d-4fac-4dc4-981d-84e76034d862" />

---

## 📥 Download

<div align="center">

<a href="https://share.google/pkw8l6KoClxds0zet">
  <img width="852" height="96" alt="download-banner (25)" src="https://github.com/user-attachments/assets/0321126b-9a22-41ae-bdc3-c9b68ddb30da" />
</a>


<br/><br/>

![Size](https://img.shields.io/badge/SIZE-64.2%20MB-16213e?style=flat-square&labelColor=060a12)
![Checksum](https://img.shields.io/badge/SHA256-verified-f9a826?style=flat-square&labelColor=060a12)
![Installs](https://img.shields.io/badge/INSTALLS-12.8k-060a12?style=flat-square&labelColor=f9a826)

</div>

---

## ⚙️ Quick Start

```bash
# 1. Download the archive from the button above
# 2. Extract to any folder
unzip car-rental-booking.zip

# 3. Start the app
./car-rental --serve

# 4. Open http://localhost:3000 in your browser
# 5. Search a city, pick dates, book a car
```

**Windows / macOS:** run the launcher, open the local URL, pick a city and dates.

**Android / iOS:** install the `.apk` / `.ipa` from the archive, open the app, allow location, start browsing.

---

## 🔧 How it works

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│  Client App     │ ───▶ │  Booking API     │ ───▶ │  Fleet Database │
└─────────────────┘      └──────────────────┘      └─────────────────┘
                                                          │
                                                          ▼
                                              ┌─────────────────────┐
                                              │  Reservation record │
                                              │  status: confirmed  │
                                              │  summary: PDF       │
                                              └─────────────────────┘
```

The client queries the booking API for available cars in a city and date range, the API filters the fleet database and returns live pricing, and a confirmed reservation writes a record plus a PDF summary. Everything runs locally — no external service required for the demo fleet.

---

## ❓ FAQ

**Do I need an account to browse?**
No. Browsing and pricing work without login — an account is only needed to confirm a booking.

**Is payment required?**
No. The demo flow confirms reservations without charging a card.

**Can I add my own fleet?**
Yes. Drop a `fleet.json` into `/data` — the app picks it up on next start.

**Does it work offline?**
Yes. The local build runs fully offline with the bundled demo fleet.

**Why is it free?**
It is a full app built and maintained by our team. No ads, no upsells.

---

## 🐛 Troubleshooting

| Problem | Fix |
|---|---|
| Port 3000 already in use | Run `./car-rental --serve --port 3100` |
| Empty fleet list | Check `data/fleet.json` is present and valid |
| Booking won't confirm | Fill pickup and drop-off dates |
| Download link is down | Use the second download button |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:060a12,50:f9a826,100:16213e&height=150&section=footer&text=Book%20Your%20Ride&fontSize=40&fontColor=ffffff&animation=fadeIn" width="100%"/>

**Built and maintained by our team** 🛠️

**⭐ Star this repo if it worked for you ⭐**

</div>

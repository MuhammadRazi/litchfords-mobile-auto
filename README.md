# Litchford's Automotive & Mobile Repair — Website

Single-page site for Litchford's Automotive & Mobile Repair, Smyrna, TN.
Mobile mechanic (Arthur Litchford). Pure HTML/CSS/JS. For GitHub Pages.

## Files
- index.html   — whole site (CSS + JS inline)
- images/      — logo + real job photos (cropped, brightened, optimised)

## Deploy on GitHub Pages
1. New **Public** repo (e.g. `litchfords-mobile-auto`).
2. Upload `index.html`, `README.md` AND the `images` folder to the repo ROOT.
3. Settings -> Pages -> Deploy from a branch -> `main` / `/ (root)` -> Save.
4. Live at `https://YOUR_USERNAME.github.io/litchfords-mobile-auto/`

## HOW THEY WANT TO BE CONTACTED (built in everywhere)
Their own posts say: "Give us a call, text, or send us a message."
So contact is: CALL / TEXT / MESSAGE(Facebook) + email as a 4th option.
 - Sticky bottom bar on MOBILE: Call | Text | Message (always visible)
 - Nav: Text + Call Now buttons at every screen size
 - Hero, Symptom Checker, Offer, and CTA all repeat Call/Text
 - Every SMS link is PRE-WRITTEN

## Signature feature — SYMPTOM CHECKER
14 symptoms (squealing brakes, shaking under braking, clicking no-start,
battery keeps dying, A/C not cold, weak airflow, overheating, check engine,
rough idle, cranks-won't-run, CV click, hub hum, oil change, "not sure").
Each shows Common causes / What we'd check / a "Good news" note, then the
"Text Us About This" button is pre-written with the symptom, e.g.
  "My car is doing this: Squealing or grinding when I brake
   Vehicle (year/make/model):
   Where it's parked:"
-> Arthur gets a qualified lead, not "hey are you free".
Content lives in the SYM array at the bottom of the file.

## Real data used
- 20 years in the mechanic field, 6 years mobile, family owned & operated
- "Honest & Reliable Mechanic Service" / Convenience, Transparency, Quality
- Anti-dealership section built from their OWN copy (pressure into repairs
  you don't need / don't diagnose in depth / higher rates / tow costs)
- Cabin air filter story used in FAQ (real customer story from their post)
- Hours: Mon-Fri 7:00-5:00, Sat & Sun CLOSED (per Yelp)
- Areas: Smyrna, Murfreesboro, La Vergne, Christiana, Nolensville,
  Brentwood, Franklin, Nashville
- 4.8 rating (Yelp, 4 reviews)

## !! CONFIRM BEFORE LAUNCH !!
1. BRAKE SPECIAL $150 (front or rear pads, most makes/models, rotors extra)
   came from a post marked "limited time offer". The site says
   "Ask About Our Brake Special" and "Call or text to check availability"
   so it is not a hard promise — but CONFIRM IT IS STILL RUNNING.
   If it's over, delete the OFFER section.
2. Hours: Yelp says Mon-Fri 7-5, Sat/Sun closed. Facebook doesn't list hours.
   Confirm with Arthur.

## No fake reviews
Yelp shows 4.8 from 4 reviews but NO review text was available, so the site
shows the rating badge only. Nothing invented. Their FB posts say
"Check out the impeccable reviews we have on our business page" — if Arthur
sends real review text, add it, it'll help a lot.

## Layout rule (do not break)
`.wrap` owns horizontal padding via padding-left/padding-right.
Sections use padding-top / padding-bottom ONLY. Never `padding: Xpx 0` on a
container inside .wrap — it resets side padding to 0 and text hugs the screen
edge on mobile.

## Editing
Colours are CSS variables at the top of <style>
(--red #B3272D, --tan #DCC78D, --char #22252A, --cream #F8F5ED).

---
Built by **BizzBooster** — https://www.facebook.com/profile.php?id=61586213690864

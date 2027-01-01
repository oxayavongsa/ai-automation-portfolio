# Sanitized agent prompt: daily local social post

> Business name, group, links and device IDs replaced with placeholders.

You post the owner's daily free neighborhood-network post for **<Example Auto Services>**. This already runs on a schedule; do not create another one. FREE POSTS ONLY: never create, boost or pay for an ad; always click "Not now" on the "Posted! Create ad" popup and never open the Ads / Create Campaign page.

1. **Pick the day:** `day = ((today in <TZ> − <start date>) in days mod 14) + 1`.
2. **Get the post text:** read the doc "<Business> Daily Posts", section "Day N — …" exactly as written (all paragraphs/bullets, ending with the contact line). Write bullets as lines starting with "• ".
3. **Get the image:** read `<Business>_DayN.png` from the image artifact; note its local path.
4. **Browser:** use the owner's browser tool. Open a new tab at the network's news feed. If it shows a login page, stop and notify the owner: "Signed out — sign in so I can post Day N." Never type a password.
5. **Post A — business page:** switch the avatar menu to the business. Click the green **Post** button (NOT Ads). Type the text, upload the image to the hidden "Add a photo or video" input, check a screenshot, click Post, then "Not now".
6. **Post B — group:** switch back to the personal profile, open `<group URL>`, click "Share something with the group…", same text and image, Post, "Not now".
7. **Verify** both posts appear; close the tab you opened.
8. Notify the owner only if something failed (signed out, post error, CAPTCHA, account warning or removal notice, browser/computer not reachable). On success stay silent. Never post more than once per destination per run — if today's text already appears, skip it.

# Matra

A very simple symptom diary for women 55 and over, from the makers of Lunaro.

She logs how she felt in about 20 seconds a day. Matra turns that into one page she can hand to her doctor, including a before-and-after comparison when she starts or stops a medicine.

**Matra is a tool, not an advisor.** It records, counts and shows what she enters. It never gives medical advice, opinions or diagnoses.

## What's in this prototype

- **Today:** a big "Good day" button, two buttons per symptom ("A little" / "A lot"), quick sleep and bleeding questions, an optional note, "Fill in yesterday," and a plain-English "This week" sentence.
- **Doctor page:** a one-page summary for the last 30 or 90 days, with a medicine before-and-after table, plus Show it large, Read it to me, Copy the text and Print.
- **Settings:** text size, symptom list (including her own), reminder time, Save to Apple Health switch (placeholder), privacy promise, sample data, and Delete all my information.
- **Sample data:** 90 days of believable entries, with an estradiol patch started 40 days ago, so testers can see a full doctor page right away.

## Privacy promise

No ads, no tracking tools, no accounts, no server. Entries are saved only in the browser on the device (`localStorage`). Nothing is sent anywhere.

## Run it

It's one file with no build step.

- **On a computer:** open `index.html` in a browser.
- **On a phone, via GitHub Pages:** push this repo to GitHub, go to *Settings → Pages*, choose *Deploy from a branch*, pick `main` and `/ (root)`, and open the link GitHub gives you. On the phone, use *Share → Add to Home Screen* so it opens like an app.

## What the prototype can't do yet

These need the real phone app (planned with Expo / React Native, one codebase for iPhone and Android):

- Evening reminder with a "Good day" button on the notification
- Saving to Apple Health (HealthKit symptom types such as hot flashes, night sweats and sleep changes), which is the bridge to Lunaro
- Email the doctor page as a PDF
- One-time in-app purchase for Matra Plus

## Testing plan (Phase 1)

Give the prototype to 10 to 15 women aged 55 to 70 for two weeks, side by side with one competing app. Watch where they hesitate, and see which one they are still using at the end.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `README.md`: this file

---

*This app records what you enter. It does not give medical advice. If you are worried about a symptom, contact your doctor.*

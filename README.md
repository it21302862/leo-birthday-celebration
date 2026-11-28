# Leo's First Birthday

A responsive, static birthday invitation website. The site is served directly from
`index.html`; it does not need a build step or a package install.

## Run locally

Open `index.html` in a browser, or use any static file server. No framework or
build command is required.

## Publish on Vercel

1. Push this repository to GitHub and import it in Vercel.
2. Leave the Framework Preset as **Other**.
3. Leave the Build Command and Output Directory empty.
4. Deploy. Vercel will serve `index.html` from the project root.

## Before sharing the invitation

- Replace the sample photos in `index.html` with Leo's photos.
- Update the date, venue, schedule, attire, and RSVP copy to match the event.
- To enable the countdown, set `data-event-date` on `.countdown` to an ISO date
  and time, for example `2027-06-12T15:30:00-04:00`. Leave the value empty to
  show “Party date coming soon!”.
- Connect an RSVP service such as Formspree, then set `RSVP_ENDPOINT` in the
  script at the bottom of `index.html` to the form's submission URL. The form
  intentionally does not display a success message or claim an RSVP was received
  until the endpoint is configured and accepts the submission.

This is a static site: it does not store RSVP data itself. The RSVP endpoint is
responsible for receiving and storing submissions.

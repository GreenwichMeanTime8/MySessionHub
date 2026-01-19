# Privacy Policy (MySessionHub)

**Last updated:** January 19, 2026

MySessionHub is a Chrome extension that helps users view and sync their Microsoft Outlook (Microsoft 365 / Outlook on the web) calendar events in a simple popup interface.

## Summary

- The extension does **not** run a developer-controlled backend server.
- The extension does **not** sell or share user data with third parties.
- Data is used only to provide the extension’s single purpose: displaying the user’s Outlook calendar events.

## Data the extension accesses

The extension may access the following data during normal operation:

- **Outlook calendar event data** (e.g., subject, organizer, start/end time, location, and a link to the event) retrieved from Outlook on the web APIs.
- **Authentication/session data** required to access Outlook calendar APIs (e.g., an authorization bearer token observed from Outlook on the web requests).

## How the data is used

- Calendar data is fetched from Outlook on the web and displayed to the user in the extension UI.
- Session/authentication data is used to authorize requests to Outlook calendar APIs on the user’s behalf.

## Data storage

- The extension stores session/authentication data and a cache of fetched calendar events **locally in the user’s browser** (Chrome extension storage).
- The extension does not transmit stored data to any developer servers.

## Data sharing and selling

- The extension does **not** sell user data.
- The extension does **not** share user data with third parties.

## Permissions rationale

- **Host permissions (Outlook domains):** Needed to open Outlook on the web calendar and to retrieve calendar events from Outlook web endpoints.
- **webRequest:** Used to observe Outlook web requests in order to detect an authorization bearer token for authenticating calendar API requests.
- **storage:** Used to store session state and cached calendar events locally to improve performance and reduce repeated sign-ins.

## Data retention and deletion

- Cached data is stored locally and can be removed by uninstalling the extension or clearing the extension’s storage.

## Changes to this policy

We may update this policy from time to time. The “Last updated” date at the top indicates the latest revision.

## Contact

If you have questions about this privacy policy, contact the developer via the support channel listed on the Chrome Web Store item page.

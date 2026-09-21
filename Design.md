# Rough Sketch
<img alt="F6381FCE-FD59-4173-8CBC-5D886B7257A1_1_201_a" src="https://github.com/user-attachments/assets/eeb99b72-450b-4ecb-aaeb-8f0c0dee3b0f" />
<img alt="571BFEA7-F62E-46E7-B65C-E3CBB9561D67_1_201_a" src="https://github.com/user-attachments/assets/6b01070b-1915-4d0c-a1f8-e52766f07067" />
<img alt="1D9F5687-AD52-4C80-A9FE-57B9AAB49658_1_201_a" src="https://github.com/user-attachments/assets/e1c29c54-ffe1-41f9-847f-21dedfa39be6" />
<img alt="99BA0865-1CD6-4152-BA12-4578D611309D_1_201_a" src="https://github.com/user-attachments/assets/32688db5-4c33-4330-8486-3613b26324d3" />
<img alt="CS421-4 2" src="https://github.com/user-attachments/assets/6960c334-4edf-46b9-b27d-d1c2a41ac4dd" />

---

# Finalized Design

## Color Palette
+ HomeGuard uses a simple and intentional color palette built around trust and clarity. The primary brand color is a deep forest green, used throughout the sign up and log in panels as well as primary action buttons like Create account and Log in. This color was chosen to convey security and calm rather than the alarm-heavy reds common in cybersecurity tools. The background across all internal pages is a light warm gray rather than pure white, which reduces eye strain for users who may have the dashboard open for extended periods. Status colors follow a straightforward convention: red for flagged, green for normal, and yellow or amber for review, making it easy for users to interpret device and alert status at a glance without reading every label. Accent text such as the Flagged badge label and the Recommended review heading uses color sparingly so those elements stand out when they appear.

## Typography
+ The application uses a clean sans-serif typeface throughout, which reinforces the goal of being approachable and easy to read for non-technical users. Headings like "Good morning, Kylie" and "Recent Alerts" are set in a larger bold weight to establish hierarchy and help users orient themselves on each page quickly. Body text and table content are set in a lighter regular weight at a comfortable reading size. Labels like device type, IP address, and timestamps are rendered in a smaller muted gray to indicate they are secondary information without removing them entirely.

## Visual Conventions
+ Several design conventions are used consistently across all screens. The HomeGuard logo and name appear in the top left corner of every page, grounding the user in the application at all times. The top navigation bar is present on every internal page with the same three options; Dashboard, Devices, and Alerts. This is so users always know how to get where they need to go. Color coded status badges appear on both the devices page and the dashboard using the same red, green, and yellow system so the meaning transfers between pages without the user having to relearn it. Cards and panels use a clean white background with subtle borders to separate content sections without feeling cluttered. Action buttons use the dark green brand color for primary actions and a white outlined style for secondary actions, making the most important choice visually obvious on any given screen. 

## Page 1: Sign Up
<img alt="Screenshot 2026-09-21 at 10 51 26 AM" src="https://github.com/user-attachments/assets/6cfb66d9-d723-45c4-93e3-6bf4c5e3527b" />

+ The sign up page is the entry point for new users creating a HomeGuard account. It collects basic information including first name, last name, email address, and a password with a confirmation field to prevent typos. There is a terms of service and privacy policy checkbox that the user must agree to before creating their account. The left side of the page features a dark green branded panel with the tagline "Protection starts with visibility" along with three bullet points summarizing what the system offers, seeing every connected device, getting clear actionable alerts, and staying in control. This panel serves as a quick pitch to a new user on why they should sign up. Once the account is created the user is taken to the dashboard. Users who already have an account can navigate directly to the log in page through the link at the bottom.

## Page 2: Log In
<img alt="Screenshot 2026-09-21 at 10 50 56 AM" src="https://github.com/user-attachments/assets/e96fbc3f-6114-4cbd-a4b7-ef9ef8a1c335" />

+ The log in page is where returning users access their HomeGuard dashboard. It asks for an email address and password, with a remember me checkbox for convenience and a forgot password link for account recovery. The left side features the same dark green branded panel as the sign up page, this time with the tagline "A clearer view of your home network," keeping the experience visually consistent between the two pages. After a successful log in the user is taken directly to the dashboard. Users who do not yet have an account can navigate to the sign up page through the link at the bottom.

## Page 3: Device Page
<img alt="Screenshot 2026-09-21 at 10 49 54 AM" src="https://github.com/user-attachments/assets/49765463-3bff-4745-9d27-095df8037a4a" />

+ The devices page gives users a full list of every device currently being monitored on their home network. At the top it displays how many devices are being tracked and includes an add device button for manually adding something new. Each device is shown in a table with five columns; device name, type, IP address, last active timestamp, and current status. The status is displayed as a color coded badge, either green for normal or red for flagged, so users can immediately spot which devices need attention without reading through every row. There is a search bar to filter devices by name and toggle buttons to switch between viewing all devices or filtering by status. A three dot menu on the right of each row allows for additional actions like editing or removing a device. From this page users can navigate to the dashboard or alerts page through the top navigation bar, and clicking on an individual device would connect to that device's detail view.

## Page 4: Report Page
<img alt="Screenshot 2026-09-21 at 10 50 07 AM" src="https://github.com/user-attachments/assets/ea247a6f-da6a-45f5-95b0-0b81be036f99" />

+ The alerts page is where users go to review suspicious or noteworthy activity that has been detected on their network. On the left side is a list of recent alert events, each showing the device name, timestamp, a short title of what happened, and a one sentence plain language description of the event. Alerts are visually distinguished by severity; a red shield icon for flagged events and a yellow triangle for warnings. When a user clicks on an alert the right side panel expands to show a detailed breakdown of that specific event, including the device involved, the destination IP address, the protocol used, and when it was first observed. Below the details there is a recommended review section that tells the user in plain language what they should consider doing, along with two action buttons; Pause device and Mark as safe. This page connects back to the dashboard through the top navigation bar and links directly to the devices page if the user wants to investigate a specific device further.

## Page 5: Dashboard Page
<img alt="Screenshot 2026-09-21 at 10 49 30 AM" src="https://github.com/user-attachments/assets/c6e0be40-d787-4c91-aaa6-209298ea49f9" />

+ The dashboard is the main home screen users land on after logging in. It opens with a personalized greeting using the user's name and a status message letting them know their network is online and protected. Three summary cards across the top give an overview; how many devices are being monitored, how many active alerts need attention, and the overall network status. Below that the page is split into two panels. The left panel shows a condensed list of connected devices with their current status badges. The right panel shows recent alerts with a short description of each event and its severity badge. Both panels include links to their respective full pages. The dashboard connects to every other page in the application through the top navigation bar and serves as the central hub the user returns to after completing any task.

---

# Core Workflow
> Detect alert -> display messages -> feedback

## The following describes how a user moves through the application when they discover a device has been flagged.

+ The user opens HomeGuard and lands on the dashboard. The three summary cards immediately show that there are 2 active alerts and that the entrance camera has a red flagged badge in the devices panel. The user clicks on the Alerts tab in the top navigation bar and is taken to the alerts page. The entrance camera alert appears at the top of the list with a red flagged badge, a timestamp, and a plain-language description of what happened. The user clicks on the alert and the right side detail panel opens, showing the destination IP address, protocol, time first observed, and a recommended action. The user reads the recommendation and clicks either Pause device or Mark as safe depending on whether they recognize the activity. At any point they can click Devices in the top navigation bar to pull up the full device list and investigate further, or return to the dashboard to check the updated network status. 

---

# Usability Review
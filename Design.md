# Rough Sketch
<img alt="F6381FCE-FD59-4173-8CBC-5D886B7257A1_1_201_a" src="https://github.com/user-attachments/assets/eeb99b72-450b-4ecb-aaeb-8f0c0dee3b0f" />
<img alt="571BFEA7-F62E-46E7-B65C-E3CBB9561D67_1_201_a" src="https://github.com/user-attachments/assets/6b01070b-1915-4d0c-a1f8-e52766f07067" />
<img alt="1D9F5687-AD52-4C80-A9FE-57B9AAB49658_1_201_a" src="https://github.com/user-attachments/assets/e1c29c54-ffe1-41f9-847f-21dedfa39be6" />
<img alt="99BA0865-1CD6-4152-BA12-4578D611309D_1_201_a" src="https://github.com/user-attachments/assets/32688db5-4c33-4330-8486-3613b26324d3" />
<img alt="CS421-4 2" src="https://github.com/user-attachments/assets/6960c334-4edf-46b9-b27d-d1c2a41ac4dd" />

---

# Finalized Design
+ Tool Used
+ Font
+ Colour

## Page 1: Sign Up
<img alt="Screenshot 2026-09-21 at 10 51 26 AM" src="https://github.com/user-attachments/assets/6cfb66d9-d723-45c4-93e3-6bf4c5e3527b" />

+ The sign up page is the entry point for new users creating a HomeGuard account. It collects basic information including first name, last name, email address, and a password with a confirmation field to prevent typos. There is a terms of service and privacy policy checkbox that the user must agree to before creating their account. The left side of the page features a dark green branded panel with the tagline "Protection starts with visibility" along with three bullet points summarizing what the system offers, seeing every connected device, getting clear actionable alerts, and staying in control. This panel serves as a quick pitch to a new user on why they should sign up. There is also a link at the bottom for users who already have an account to navigate directly to the log in page instead.

## Page 2: Log In
<img alt="Screenshot 2026-09-21 at 10 50 56 AM" src="https://github.com/user-attachments/assets/e96fbc3f-6114-4cbd-a4b7-ef9ef8a1c335" />

+ The log in page is where returning users access their HomeGuard dashboard. It asks for an email address and password, with a remember me checkbox for convenience and a forgot password link for account recovery. The left side again features the dark green branded panel, this time with the tagline "A clearer view of your home network" and a short description reinforcing the system's purpose. At the bottom there is a link for users who do not have an account yet to navigate to the sign up page. The overall layout mirrors the sign up page intentionally, keeping the experience consistent and familiar between the two.

## Page 3: Device Page
<img alt="Screenshot 2026-09-21 at 10 49 54 AM" src="https://github.com/user-attachments/assets/49765463-3bff-4745-9d27-095df8037a4a" />

+ The devices page gives users a full list of every device currently being monitored on their home network. At the top it displays how many devices are being tracked and includes an add device button for manually adding something new. Each device is shown in a table with five columns, device name, type, IP address, last active timestamp, and current status. The status is displayed as a color coded badge, either green for normal or red for flagged, so users can immediately spot which devices need attention without reading through every row. There is also a search bar to filter devices by name and toggle buttons to switch between viewing all devices or filtering by status. A three dot menu on the right of each row likely allows for additional actions like editing or removing a device.

## Page 4: Report Page
<img alt="Screenshot 2026-09-21 at 10 50 07 AM" src="https://github.com/user-attachments/assets/ea247a6f-da6a-45f5-95b0-0b81be036f99" />

+ The alerts page is where users go to review suspicious or noteworthy activity that has been detected on their network. On the left side is a list of recent alert events, each showing the device name, timestamp, a short title of what happened, and a one sentence plain language description of the event. Alerts are visually distinguished by severity, a red shield icon for flagged events and a yellow triangle for warnings that may need attention. When a user clicks on an alert, the right side panel expands to show a detailed breakdown of that specific event, including the device involved, the destination IP address, the protocol used, and when it was first observed. Below the details there is a recommended review section that tells the user in plain language what they should consider doing, and two action buttons, one to pause the device and one to mark it as safe. This page is the core of what makes HomeGuard useful to a non-technical user, it not only tells them something happened but explains what it means and gives them a clear next step.

## Page 5: Dashboard Page
<img alt="Screenshot 2026-09-21 at 10 49 30 AM" src="https://github.com/user-attachments/assets/c6e0be40-d787-4c91-aaa6-209298ea49f9" />

+ The dashboard is the main home screen users land on after logging in. It opens with a personalized greeting using the user's name and a reassuring status message letting them know their network is online and protected. Three summary cards across the top give an at-a-glance overview of the most important information, how many devices are being monitored, how many active alerts need attention, and the overall network status. Below that the page is split into two panels. The left panel shows a condensed list of connected devices with their current status badges so users can quickly see if anything has been flagged. The right panel shows recent alerts with a short description of each event and its severity badge. Both panels have links to view the full devices and alerts pages respectively. The dashboard is designed to answer the two most important questions a user has the moment they open the app, is everything okay, and if not, what needs my attention right now.

---

# Core Workflow
> Detect alert -> display messages -> feedback


---

# Usability Review
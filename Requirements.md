## Required
**Core functionality / Proposed PoCs**

1. **Capture live network traffic**
   - Capture live network traffic on a test network using Scapy/pyshark

2. **Divide captured packet information into per-device records**
   - Parse captured packets into per-device flow records (source/dest IP, port, protocol, packet size, timestamp)
   - Extract flow features per device (connection frequency, destination diversity, byte counts, protocol mix)

3. **Store metadata only, no payload**
   - Store flow/feature data in a database

4. **Create an anomaly detection feature**
   - Train an anomaly detection model on baseline/normal traffic

5. **Create a scoring system for severity of anomalies**
   - Score incoming device traffic against the trained model and produce an anomaly score

6. **Create a threshold where the anomaly becomes suspicious**
   - Flag a device as "suspicious" when its anomaly score crosses a threshold

7. **Connect frontend dashboard to backend API**

8. **Put all the information in a user-friendly manner for the frontend**
   - Backend API that serves device status and alert data to the frontend

9. **Build a minimum dashboard — output only (explanation of abnormal behavior)**
   - Report page
     - Display anomaly information including the reason it was flagged
     - Show relevant packet details such as source IP, port, and packet size
     - Translate anomaly findings into plain-language alerts a non-technical user can understand

10. **Evaluate the performance of the model against a public dataset**
    - CICIDS2017

---

## Desired

11. **Enrich the dashboard**
    - Home page
      - Packet information in a user-friendly view
      - Device name
      - Timeline
    - Contact page
      - User help page
      - Link to a wiki of everything
    - Devices page
      - Device name
      - Device information
      - Device type
      - Location
    - Login page to allow users to track their network
      - Login page
      - Sign-up page

12. **Deploying and testing on a real home network**
    - Test the system with an actual network

13. **Labeling behavior (user feedback)**
    - Let users mark normal or abnormal behavior so the model can learn each device's normal behavior
    - Front-end: user input for feedback
    - Back-end & model: reflect the user input in the model

14. **History page**
    - Show device behavior history (e.g. past 7 days or 30 days)

---

## Aspirational

15. **AI chatbot**
    - Users can ask what an alert means and what action to take to keep their network safe
    - Build a reference/dictionary of alert types to feed the AI
    - Add a chat box to the dashboard

16. **Notification when abnormal behavior is detected**

17. **Turn the model into a supervised model, or add a supervised layer on top of the system**

---


### Dashboard
<img src="https://github.com/user-attachments/assets/ad068eb3-e527-4d2d-931d-12f06170cae2" />
<img width="1902" height="1279" alt="F6381FCE-FD59-4173-8CBC-5D886B7257A1_1_201_a" src="https://github.com/user-attachments/assets/a13b815b-f6e8-4bb8-a347-9a8154d2dedd" />
<img width="1836" height="1070" alt="571BFEA7-F62E-46E7-B65C-E3CBB9561D67_1_201_a" src="https://github.com/user-attachments/assets/f72ff426-dc73-4725-84c9-ccda44666414" />
<img width="1736" height="1139" alt="1D9F5687-AD52-4C80-A9FE-57B9AAB49658_1_201_a" src="https://github.com/user-attachments/assets/00eb8e81-d046-43e0-918e-23316a4829d7" />
<img width="1822" height="1122" alt="99BA0865-1CD6-4152-BA12-4578D611309D_1_201_a" src="https://github.com/user-attachments/assets/56e5ffe3-cc6a-442e-81fe-733b053e6777" />


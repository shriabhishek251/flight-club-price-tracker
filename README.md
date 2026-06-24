# ✈️ Flight Club - Flight Price Tracker

A Python application that monitors flight prices and automatically notifies users when cheaper flights are found.

This project searches for flights, compares prices with predefined target prices stored in Google Sheets (via Sheety), and sends alerts through WhatsApp and email when a better deal becomes available.

---

## 🚀 Features

- 🔍 Search flights for multiple destinations
- ✈️ Find the cheapest available flight
- 🔄 Search direct flights first, then indirect flights if necessary
- 📊 Store destination data in Google Sheets using Sheety API
- 📉 Update lowest prices automatically
- 📧 Send email notifications to users
- 💬 Send WhatsApp alerts
- ⚡ Cache API requests to reduce unnecessary calls

---

## 🛠️ Technologies Used

- Python
- Requests
- Requests Cache
- Sheety API
- SerpAPI
- Twilio (WhatsApp)
- SMTP (Email)
- Python-dotenv

---

## 📁 Project Structure

```
.
├── main.py                   # Main program
├── data_manager.py           # Handles Google Sheet data
├── flight_search.py          # Flight search functionality
├── flight_data.py            # Finds cheapest flight and stores flight info
├── notification_manager.py   # Email and WhatsApp notifications
├── requirements.txt
└── .env                      # Environment variables (not included)
```

---

## ⚙️ Setup

### 1. Clone the Repository

```bash
git clone https://github.com/shriabhishek251/flight-club-price-tracker.git
cd flight-club-price-tracker
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Create a `.env` File

```env
# Sheety
SHEETY_PRICES_ENDPOINT=
SHEETY_USERS_ENDPOINT=
SHEETY_USERNAME=
SHEETY_PASSWORD=

# SerpAPI
SERP_API_KEY=

# Twilio
TWILIO_SID=
TWILIO_AUTH_TOKEN=
TWILIO_WHATSAPP_NUMBER=
MY_WHATSAPP_NUMBER=

# Email
EMAIL=
PASSWORD=
```

---

## 📋 How It Works

1. Retrieves destination data from Google Sheets.
2. Gets customer email addresses.
3. Searches for flights within the next six months.
4. Finds the cheapest available flight.
5. If a lower price than the stored target price is found:
   - Updates the Google Sheet.
   - Sends WhatsApp notifications.
   - Sends email alerts to all users.

---

## ▶️ Run

```bash
python main.py
```

---

## Example Alert

```
Low price alert!

Only GBP 245 to fly direct from LHR to CDG,
departing on 2026-07-15 and returning on 2026-07-22.
```

---

## 📚 APIs Used

- **SerpAPI** – Flight Search
- **Sheety API** – Google Sheets Database
- **Twilio API** – WhatsApp Messaging
- **SMTP** – Email Notifications

---

## Future Improvements

- Add Streamlit dashboard
- Store users in a database
- Schedule periodic checks with cron jobs
- Add Telegram notifications
- Docker support
- Deploy to cloud

---

## Author

**Abhishek Kumar**

Learning Python through the **100 Days of Code** challenge and building real-world projects along the way.
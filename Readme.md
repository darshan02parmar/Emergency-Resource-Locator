# Emergency Resource Locator

Emergency Resource Locator is a real-time web application that helps users quickly find nearby emergency services such as ambulances, police stations, fire brigades, hospitals, and shelters based on their live location.

The project uses Flask for the backend and Leaflet.js for interactive maps, allowing users to view nearby emergency resources and respond quickly during urgent situations.

---

## 🚀 Features

* 📍 Live Location Tracking using browser geolocation
* 🗺 Interactive Map Visualization with Leaflet.js
* 🚑 Nearby Emergency Services Finder
* 🔔 Emergency Alert Button to report emergencies instantly
* 📢 Distress Message Generator with live location details
* 🔄 Real-Time Updates for emergency unit locations
* 📱 Responsive Design for desktop and mobile devices

---

## 🛠 Tech Stack

### Backend

* Python
* Flask
* Flask-CORS

### Frontend

* HTML
* CSS
* JavaScript

### Libraries & APIs

* Leaflet.js
* OpenStreetMap
* Browser Geolocation API

---

## 📂 Project Structure

```bash
Emergency-Resource-Locator/
│
├── static/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
│
├── templates/
│   └── index.html
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 🔧 Setup & Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/Emergency-Resource-Locator.git
cd Emergency-Resource-Locator
```

### 2️⃣ Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment:

#### For Windows

```bash
venv\Scripts\activate
```

#### For Mac/Linux

```bash
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

If `requirements.txt` is not available, install dependencies manually:

```bash
pip install flask flask-cors
```

### 4️⃣ Run the Flask Server

```bash
python app.py
```

The server will start at:

```bash
http://127.0.0.1:5000
```

### 5️⃣ Open the Application

Open your browser and visit:

```bash
http://127.0.0.1:5000
```

---

## 📸 How to Use

1. Allow location access in your browser.
2. Your current location will appear on the map.
3. Click on the "Report Emergency" button.
4. Nearby emergency services will be displayed.
5. Use the "Send Distress Message" button to share your live location.

---

## 🌟 Future Improvements

* Add hospital and pharmacy search
* Add emergency contact quick-call buttons
* Add dark mode support
* Add filters for nearest, open, and available services
* Add user authentication and saved locations
* Add multilingual support
* Add chatbot assistance for emergencies

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Make your changes
4. Commit your code

```bash
git commit -m "Added new feature"
```

5. Push to your branch

```bash
git push origin feature-name
```

6. Open a Pull Request

---

## 📜 License

This project is open-source and available under the MIT License.

---

## 💡 Suggestions or Issues

If you have any suggestions, bug reports, or feature requests, feel free to open an issue or submit a pull request.

---

## ⭐ Support

If you found this project useful, consider giving it a star on GitHub.

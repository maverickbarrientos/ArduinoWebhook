# ArduinoWebhook

A simple project that reads sensor data from an Arduino via serial communication and broadcasts it in real time to connected clients using Flask and Socket.IO.

---

## Prerequisites

Make sure you have the following installed before proceeding:

- [Python 3.10+](https://www.python.org/downloads/)
- [Git](https://git-scm.com/downloads)
- Arduino IDE (for uploading the sketch to your board)

---

## Getting Started

### 1. Clone the Repository

Open **Command Prompt** or **PowerShell** and run:

```bash
git clone https://github.com/yourusername/ArduinoWebhook.git
cd ArduinoWebhook
```

---

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment:

```bash
venv\Scripts\activate
```

You should see `(venv)` appear at the start of your terminal line.

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Upload the Arduino Sketch

1. Open **Arduino IDE**
2. Open the sketch file located in the `/arduino` folder of the project
3. Connect your Arduino board via USB
4. Select the correct **Board** and **Port** under `Tools`
5. Click **Upload**

---

### 5. Configure the Serial Port

Open `arduino.py` and update the COM port to match your Arduino:

```python
arduino = serial.Serial("COM4", baudrate=9600, timeout=1)
```

To find your COM port, go to **Device Manager → Ports (COM & LPT)** and look for your Arduino device.

---

### 6. Run the Flask Server

```bash
python main.py
```

The server will start at `http://127.0.0.1:5000`.

---

### 7. Run the Serial Reader

Open a **second terminal**, activate the virtual environment again, then run:

```bash
venv\Scripts\activate
python arduino.py
```

The serial reader will now listen to the Arduino and forward data to the Flask server, which broadcasts it to all connected clients via Socket.IO.

---

## Project Structure

```
ArduinoWebhook/
├── templates/          # HTML templates
│   └── index.html
├── .env                # Environment variables
├── arduino.py          # Serial reader that forwards data to Flask
├── database.py         # Database configuration
├── main.py             # Flask + Socket.IO server
├── requirements.txt    # Python dependencies
└── README.md
```

---

## Troubleshooting

**Serial port not found**
Make sure your Arduino is connected and the COM port in `serial_reader.py` matches the one in Device Manager.

**Module not found**
Make sure your virtual environment is activated before running any script.

**Connection refused**
Make sure `app.py` is running before starting `serial_reader.py`.

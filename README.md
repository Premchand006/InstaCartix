# SmartCart BT: RFID-Enabled Shopping Assistant

This project transforms a standard shopping cart into an intelligent system using an **STM32** microcontroller. By integrating **RFID** for item tracking, an **I2C LCD** for real-time feedback, and **Bluetooth (HC-05)** for mobile connectivity, the SmartCart automates the checkout process and provides personalized product suggestions.

---

## 🚀 Features

* **RFID Inventory Management**: Automatically add or remove items by scanning RFID tags.
* **Live Cart Calculation**: Real-time tracking of item count and total price (calculated in cents to avoid floating-point errors).
* **Bluetooth Connectivity**: Pairs with a smartphone to transmit cart data and cross-sell suggestions.
* **Visual & Audio Feedback**: 16x2 LCD display for status updates and a buzzer for scan confirmations/errors.
* **Smart Suggestions**: When an item is added, the system recommends a complementary product via Bluetooth.
* **Connection Monitoring**: Detects Bluetooth link status via the HC-05 `STATE` pin.

---

## 🛠 Hardware Components

| Component | Description |
| --- | --- |
| **STM32F4 (or similar)** | Core Microcontroller |
| **MFRC522** | RFID Reader (SPI) |
| **HC-05** | Bluetooth Module (UART) |
| **LCD 16x2 with I2C** | Visual Interface |
| **Active Buzzer** | Audio Notifications |

---

## 📌 Pin Mapping

| Peripheral | STM32 Pin | Function |
| --- | --- | --- |
| **HC-05 RX** | PA9 (TX) | Bluetooth Transmit |
| **HC-05 TX** | PA10 (RX) | Bluetooth Receive |
| **HC-05 STATE** | PA0 | Connection Status |
| **RC522 SCK** | PA5 | SPI1 Clock |
| **RC522 MISO** | PA6 | SPI1 Data In |
| **RC522 MOSI** | PA7 | SPI1 Data Out |
| **I2C1 SDA** | PB9 | LCD Data |
| **I2C1 SCL** | PB8 | LCD Clock |
| **Buzzer** | PA1 | Output (Active High) |

---

## 💻 Software Logic

### 1. Item Toggling

The system uses a "Toggle" logic. If a tag is scanned and is already in the cart, it is **removed**. If it is not in the cart, it is **added**. This eliminates the need for a separate "remove" button.

### 2. The Database

Products are stored in a `Product` struct array containing:

* Unique UID (5 bytes)
* Product Name
* Price (in cents, e.g., `$1.50` is stored as `150`)
* Suggestion string

### 3. Bluetooth Protocol

Data is sent to the phone in a simple CSV-style format:
`CART:2,TOTAL:2.39`
Followed by detailed strings for suggestions:
`Suggestion: Try Banana`

---

## ⚙️ Setup & Installation

1. **Clone the Repository**:
```bash
git clone https://github.com/yourusername/SmartCart-BT.git

```


2. **Hardware Connection**: Wire the components according to the [Pin Mapping](https://www.google.com/search?q=%23-pin-mapping) table.
3. **RFID Tag Setup**:
* Scan your tags and note the UIDs.
* Update the `product_database[]` in `main.c` with your specific tag IDs.


4. **Build & Flash**:
* Open the project in **STM32CubeIDE**.
* Compile and flash to your board.


5. **Connect via Phone**:
* Pair your phone with "SmartCart" (Default PIN: `1234`).
* Use a Serial Terminal app (like "Serial Bluetooth Terminal" on Android) to view the cart data.



---

## 🔊 Sound Patterns

* **Single Beep**: Item successfully added/removed.
* **Double Beep**: Bluetooth connected.
* **Triple Short Beep**: Error (e.g., Cart Full or Hardware Failure).

---
el free to fork this project and add features like **Wi-Fi integration**, **Weight Sensors** for anti-theft, or a **Mobile App** UI.

**Would you like me to generate a specific mobile app layout or a Python script to log this data on a PC?**

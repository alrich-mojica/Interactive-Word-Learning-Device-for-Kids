# Interactive Word Learning Device for Kids

A hands-on learning device that teaches children letters and spelling. Kids tap RFID letter cards on a reader, and the device shows the letter on a color screen, plays its audio, and keeps score.

Built with an **ESP32** and programmed in **Arduino C++**.

---

## 🏆 Awards

**School Arduino Exhibit 2026**

| Category | Rank |
|---|---|
| Overall | 🥈 Rank 2 |
| Most Entertaining | 🥇 Rank 1 |
| Most Educational | 🥇 Rank 1 |
| Most Innovative | 🥇 Rank 1 |

---

## Overview

The device has three modes, each selected with its own button:

- **Learning Mode**: tap a letter card to see and hear the letter.
- **Quiz Mode**: find and tap the letter the device asks for.
- **Spelling Mode**: spell a word by tapping its letters in order.

## Features

- 🔤 **26 RFID letter cards**, one for each letter from A to Z.
- 🖥️ **Color TFT display** with large letters and color-coded feedback.
- 🔊 **Audio** for letters, words, mode announcements, and correct or wrong answers.
- 🎵 **Background music** that pauses for spoken audio and then restarts.
- 📊 **Quiz scoring** that tracks correct answers, wrong answers, current streak, and best streak.
- ⭐ **Star rewards** for spelling, with a bonus screen for three or more perfect words in a row.
- 🔀 **Shuffled questions**, so letters and words do not repeat until the whole set has been used.

## Modes

### 1. Learning Mode (button K1)

Tap any letter card. The letter appears on the screen and its audio plays.

### 2. Quiz Mode (button K2)

The device shows and says a random letter. Tap the matching card to score. A new letter follows every answer.

The top of the screen shows:

- `C`: correct answers
- `W`: wrong answers
- `STK`: current streak (shown from 2 in a row)
- `BEST`: best streak

### 3. Spelling Mode (button K3)

The device shows and says a word. Tap its letters in order. Correct letters turn green, and a wrong letter restarts the word.

After finishing a word, the device reviews each letter, says the word again, and awards stars:

| Mistakes on the word | Stars |
|---|---|
| 0 | ⭐⭐⭐ Perfect |
| 1 | ⭐⭐ Great |
| 2 or more | ⭐ Good |

**Word list:** APPLE, BALL, CAT, DOG, EGG, FISH, GOAT, HAT, KITE, LION, MOON, ORANGE, PIG, RAT, SUN, TOY, ZEBRA

> **Tip:** For repeated letters (such as the two Ps in APPLE), lift the card and tap it again.

## Hardware

- ESP32 development board
- MFRC522 RFID reader
- 26 RFID cards or tags
- 480×320 TFT display supported by TFT_eSPI
- YX5300 serial MP3 module with a microSD card
- Speaker
- 3 push buttons
- Power supply and jumper wires

## Wiring

| Component | Pin | ESP32 GPIO |
|---|---|---|
| MFRC522 | SDA / SS | 5 |
| MFRC522 | RST | 22 |
| MFRC522 | SCK | 18 |
| MFRC522 | MISO | 19 |
| MFRC522 | MOSI | 23 |
| YX5300 | TX | 16 (ESP32 RX) |
| YX5300 | RX | 17 (ESP32 TX) |
| Button K1 (Learning) | Signal | 27 |
| Button K2 (Quiz) | Signal | 26 |
| Button K3 (Spelling) | Signal | 25 |

Connect the other side of each button to **GND**, since the code uses internal pull-up resistors. Power the MFRC522 from **3.3V**.

The TFT display pins are not set in the sketch. They are configured in the `User_Setup.h` file of the TFT_eSPI library.

## Software and Libraries

- [Arduino IDE](https://www.arduino.cc/en/software) with the ESP32 board package
- `SPI` (included with the board package)
- `MFRC522`
- `TFT_eSPI`
- `YX5300_ESP32`

## Audio Files

The microSD card needs 49 tracks in this order:

| Track | Content |
|---|---|
| 1 to 26 | Letters A to Z |
| 27 | Correct sound |
| 28 | Wrong sound |
| 29 | Learning Mode announcement |
| 30 | Quiz Mode announcement |
| 31 | Spelling Mode announcement |
| 32 | Background music |
| 33 to 49 | The 17 words, in the order of the word list |

> **Note:** Name the files in order (`001.mp3`, `002.mp3`, and so on) and copy them one after another to a freshly formatted card. These modules may number tracks by copy order rather than by file name.

## Getting Started

1. Clone or download this repository.
2. Wire the components as shown above.
3. Install the Arduino IDE, the ESP32 board package, and the libraries.
4. Configure `User_Setup.h` for your display and pins. Make sure `LOAD_GFXFF` is enabled for the fonts.
5. Copy the audio files to the microSD card and insert it into the MP3 module.
6. Replace the card UIDs in `getLetter()` with the UIDs of your own cards. The `DumpInfo` example in the MFRC522 library can read them.
7. Open the sketch, select your ESP32 board and port, and upload.

## Usage

1. Power on the device and wait for **SELECT MODE**.
2. Press a button to choose a mode.
3. Tap letter cards on the RFID reader.
4. Press another button at any time between sounds to switch modes.

## About This Project

We developed this device for our school's Arduino Exhibit 2026, to make learning letters and spelling playful and interactive for kids.

## License

No license specified.

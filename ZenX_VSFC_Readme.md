# 🚀 VSFC — Vikram Sarabhai Flight Computer

> 🛰️ **VSFC** means **Vikram Sarabhai Flight Computer**. It is a all vehical flight computer of **ZenX**.

---

## 📦 Variants

It comes in two varents :-

### 🪶 1. Light Weight

- I contain savrel components like:
  - 🔲 ESP 32 C-3 SuperMini
  - 🎯 MPU 6500
  - 🌡️ BMP 180
  - 💾 SD Card Reder
  - 🔔 Bazzer
  - ⚡ Voltage Regulater 5V

### ⚖️ 2. Normal Weight

- I contain savrel components like:
  - 🔲 ESP 32 Wroom
  - 🎯 MPU 6500
  - 🌡️ BMP 280
  - 💾 SD Card Reder
  - 🔔 Bazzer
  - ⚡ Voltage Regulater 5V
  - 📷 Camera
  - 🔋 Voltage Meter

---

## ⚙️ Algorithum, Rules and Functions of VSFC

1. 📝 It can log data on either SD card or flash memory.
2. 🔔 It should have diffrent bazzer melodys as follow:-
   - 🎵 **Start Up:** beep 2sec, beep, beep, beep 2sec.
   - 💓 **Resting on launchpad:** Beep like hartbeet (baricadia)
   - 🚀 **launch:** 3 Sec beep
   - ⚠️ **Errors:**
     - 🎯 MPU — 4beep
     - 🌡️ BMP — 3beep
     - ❗ Both — Rapid beep
     - 💾 SD card — Rapid beep, 2sec paus, rapid beep paus
3. 💾 If SD card not detected start log in flash memory. Don't stop the flight.
4. ✅ If SD card found start log in SD card
5. 💬 Each line of code should contain comment explaning each line.
6. 📊 Data to Record:-
   - 🌡️ **BMP:** temp, alt, presser, vertical movement, horizontal movement.
   - 📈 **Max-** Alt, temp, presser, VM, HM
   - 🎯 **MPU:** AX, AY, AZ, Total accleration, GX, GY, GZ, anguler velocity, estimate orintation, roll angle, pitch angle, pitch ange, yaw angle, orintation, motion change, vibration and max of all.
7. 🎛️ After startup calibrate all sensors to zero.
8. ⏱️ Timestamp for evert second
9. ✔️ Check wether the data is valide or not.
10. 🔄 If one sensor fail rely on second and record the data.
11. 🎯 The BMP data should be super presize.
12. 🛬 Automatic off the recording after landing detection but not the bazzer.
13. ⌨️ Add different keywords to type in serial moniter to activate any fetures.
14. 📋 Flight summry at the end.
15. 🖥️ On start up the firest massage should contain name, creter, coder, type ,company name, verson, and components name.
16. 🔑 Keywords:
    - 🧹 **Clear:** Clean the log data in flash not the whole code only flight data.
    - 🛑 **Stop:** stop whole FC.
    - 📡 **Sersors:** show all sensor data for 3sec (only work befour launch)
    - 🎛️ **Calibrate:** calibrate the data to zero but also auto calibrate on startup.
    - 🔊 **Beeptest:** beep every type of melody. Each beep will first tell the type the beep.
    - 🏷️ **Type=#:** It tells which type of FC is using.
      - type=x mens light weight 🪶
      - type=y mens normal weight ⚖️
17. 🚫 Don't start recording befour launch and stop after landing with summry (only if logging in flash.)

---

<div align="center">

**🛰️ ZenX — VSFC 🛰️**

</div>

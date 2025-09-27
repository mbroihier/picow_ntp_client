# picow_ntp_client 


This repository contains C++ code intended for a Raspberry PI Pico W.  It builds a basic NTP client.  This varient of the picow_ntp_client from the pico_examples repository is intended to test my time server (https://github.com/mbroihier/time_server).

Parts:
  - Raspberry PI Pico W
  - Computer capable of programming the Pico W

Software:
  1)  Install the Pico SDK on the development computer
  2)  git clone https://github.com/mbroihier/picow_ntp_client
  3)  cd picow_ntp_client
  4)  mkdir build
  5)  cd build
  6)  cmake .. -D WIFI_SSID="your ssid" -D WIFI_PASSWORD="your wifi passwork" -D UDP_PORT="123"
  7)  make
  8)  install picow_ntp_client.uf2 onto the Pico W

Once started, this application connects to the WIFI network.  Then it looks for the NTP service (123) and when it finds it, sends a time request every 30 seconds and display what it receives from the server.

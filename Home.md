# Welcome to the Metar-Map Wiki!

This wiki will guide you through building your own Metar Map, including parts lists, printable map resources, and step-by-step assembly instructions.

---

## Table of Contents

- [Parts List](#parts-list)
- [Printable Map Resources](#printable-map-resources)
- [Assembly Guide](#assembly-guide)
- [Software Setup](#software-setup)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)

---

## Parts List

- [Raspberry Pi Zero (or similar)](https://www.amazon.com/Raspberry-Zero-Bluetooth-RPi-2W/dp/B09LH5SBPS/ref=sr_1_1?crid=3S2XTXAX4YUFP&dib=eyJ2IjoiMSJ9.3BENuF2Ktu1UHOlVshSOQbzOMw-RCTR_xgvcMZPiKB_TiMbTC0Kfmvd9ccD-1WiPJLMJqNdHo1oWbAVUEYdPMjRywUyxBLjKdrCJLC5h74NPCTTCAak0YtYWDAach9n6jRauqD7F1YDtLiMrh0jt8usRTxDjcJiPNpAyQtv7YBP-BMORAELAgqDtDDkAPC9LW2Gvmm0icgGXhc5-MtCSB5Cjkx4CzMvsPYqU3GqQrrQ.MSn2KXRrloY-66dseiaSh4hlz5jFc69nW_ZynQFkAJI&dib_tag=se&keywords=raspberry+pi+zero+2+w&qid=1758076863&sprefix=raspberry+pi+zero+2+w%2Caps%2C163&sr=8-1)
- [MicroSD Card](https://www.amazon.com/SanDisk-Extreme-microSD-UHS-I-Adapter/dp/B07FCMBLV6/ref=sr_1_11?crid=D9Q419CGYLFV&dib=eyJ2IjoiMSJ9.LAX3f6DsoasKl5zu7gLGJgca0fxcLUFa-AGDHke5KYTPkv4PTQkTYqwIvMATkm4iEVv_jaBcheHxLrW7z_SlV8qoW9wWl9zSwCICWtzUwOkVNvmON6EuLlaTv2kjoFClbYPn7ironVaA4zQl7Y40DuG5x7hs4ndOTtiG2M2hFgk_tT-W3L_FzH47NOebkLyN1CAlKeoZzUMdvB76q4EOLTSNnpdBmVJecNigyEBD9K4.MgOTyC6lhRs57D5TC1SvgvuHFntduu5qsXCKjSuxH3Q&dib_tag=se&keywords=microsd%2Bfor%2Braspberry%2Bpi&qid=1758077677&sprefix=microsd%2Bfor%2Braspberry%2Bpi%2Caps%2C154&sr=8-11&th=1)
- [Addressable LEDs (e.g., WS2812/NeoPixel strip)](https://www.amazon.com/dp/B0CCS11V7H?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1)
- [Power supply](https://www.amazon.com/Listed-iUniker-Raspberry-Supply-Switch/dp/B0B79FVPQ4/ref=sr_1_1?dib=eyJ2IjoiMSJ9.YJuNRqAe773WQMisM57WNAwtN5xKyvWbHv3E1SwwTJK3hZDTptH_kYltPpCByDAeqka2sAbbbanijfT4KjSpKhSJjmMpsCgM9yKR9GYHzVAfj0Yi3YmNeiaBklOrXjN5hsC1Vt8m-uTpslK1GPdhVn4Px_8JhMIwNdxUK_QI__HCQq-u_YPVkWJ4mQtjqrnhCosbPOK-hTKa6VHjVQALBsLmh-OkogIyYySSytJc9P4.NPbjlaUX1Dt8lUjjBUhJ_Sp76-ekfzgzeXSk_OTduDw&dib_tag=se&keywords=raspberry+pi+zero+2+w+power+supply&qid=1758077101&sr=8-1)
- [Soldering Supplies](https://www.amazon.com/Soldering-Interchangeable-Adjustable-Temperature-Enthusiast/dp/B087767KNW/ref=sr_1_5_sspa?crid=1MNKRVDS0N59D&dib=eyJ2IjoiMSJ9.SXLqDE1eAX8VFEN_EgtkVlC_sK7HHdgH_ktRjfByHqkmCu1THB4nBr15DgNQgtbE3vuFUJEaDL8Rg2D5KMcIQuJYc8rQiLmRwEX19ErE__ve_ELQ9fpTjwnrhnp_A4nnV4cDKng8J9tU0nNqBm7H5puucH07L1d8FxyrxVYcV_T4h7UUUzSO3kIEaq_xqPEig3GlVTQrnnDX7tbdoM1ZiTlq_S-e06cpFbr5movk0N20mHtfBNgetwVG3bE2FvTbAnGZHhWSFandGJnehD_Ed-ccLayBwUEL41bY6s2Agz8.EBnmzcmdzrfsOwzOe7p-QHPksPZs-BncO2gmCPwkaOI&dib_tag=se&keywords=soldering%2Biron&qid=1758077145&sprefix=solder%2Caps%2C178&sr=8-5-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)
- [Hollow Punch Set](https://www.amazon.com/Spurtar-Hollow-Leather-Gaskets-Storage/dp/B08KXZ1PP4/ref=sr_1_5?crid=3DP0800OHQFCP&dib=eyJ2IjoiMSJ9.lx9plLTrb4FbUYiQYQqQdRCxZ5iLn4r7F4B8h7rdr2hISmQHneH5jwu4UHGNPwMJb7DkNyBFvzfYHQxaNd8uy2xMRt23XScIMkv-oStMn2U3hlOdHMsdbFCK0g_yW8J0njoP2j1yRYYaEs8U9Sym2RrLSfvCNh9NHgqnqpBDXijqkshh65eR8EgOCDS56ChfsMQFHH7Kyx3-JSufzd80C7y0Eo8PAtJiO-zB4vTh643MXrgRUmY5TzKMeGLeXYKvTO9_gW0Cnf45yi4Zon2adS2pHvftj8poaTQddXojxN0.jlUYL1T7YjwdT1EALZESiH8HwyMcQxb5MEIDNWJc8LA&dib_tag=se&keywords=owden%2B6%2Bpiece%2Bhollow%2Bpunch%2Bset&qid=1758078160&sprefix=owden%2B6%2Bpiece%2Bhollow%2Bpunch%2Bset%2Caps%2C156&sr=8-5&th=1)
- [3 Pin Connectors](https://www.amazon.com/BTF-LIGHTING-Connectors-WS2812B-WS2811-WS2812/dp/B01DC0KIT2/ref=sr_1_6?crid=3FAF7U8IHMF4W&dib=eyJ2IjoiMSJ9.qgTg9INvMdiODfv-rTjHdzvk-NmaBXhswqDXKSsszCm_15Lvd4plYrg-j0StspGiqzibIz7dpFgKkHgPer6FrUw6kPqH42ZPGivckWKlS205inFG1kS_pvMwe1nbdO-ZJfw0gmtePefIVhSBJ-MqIj8dMtTIql0Dg9EnXTD0AnUzQGCZhRyG5485QqUvDT8BlEHBMxzuj8BeyXPNfuc2QjKkT9RBGeKzWPPw-BIwneifn64bAkBxfKbJROwfJOCSbuGYt0LP1nTF7XtDGwYwMR-BG_80si0uB5I9OVtEixM.et1c0WFmKo_9wNIS0eGce6_NZ0DfEmdBXs7Kv7PuDoM&dib_tag=se&keywords=led%2Bwire%2Bconnector&qid=1758077247&sprefix=led%2Bwire%2Bconnector%2Caps%2C150&sr=8-6&th=1)
- [Breadboard Wires](https://www.amazon.com/EDGELEC-Breadboard-Optional-Assorted-Multicolored/dp/B07GD2BWPY/ref=sr_1_2_sspa?crid=1VWL0AGSARAQ&dib=eyJ2IjoiMSJ9.qJE7UjNibAzbwpMmx2tJ0xtKB53SPNXSPWONOTLU7UMMc0Mb_3ZhNFvBRoDlGzUPCYx5BD8_-cgFQVOupIFrE7Bh5ljt4TyfL72xl5rrRY-hx8zOpoxQ8EWRQqZg-obVCkD6zsassXxGEWsedqgGnCr5VCfsiDfwYppfT-N176qMdIkW61WGjKjis19spZ8byxUr39Av2o39s7yDj4QVq32iYTMLszfFtqPyb1S2uuU.ptjZbh_Evew6wKkBR3NfrukkulJMzHS9x8m-7Fz6OUI&dib_tag=se&keywords=breadboard%2Bwires&qid=1758077354&sprefix=breadboard%2Bwire%2Caps%2C172&sr=8-2-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1)
- Tape or a hot glue gun
- Printed map (see the [assets](./assets/) folder). I printed mine at Staples. Make sure it is a pdf and of high quality.
- [12x18 Picture Frame](https://www.walmart.com/ip/Mainstays-12x18-Front-Loading-Wall-Picture-Frame-Black/42247818?classType=VARIANT&athbdg=L1200&from=/search)

---

## Printable Map Resources

Below are high-resolution PDF maps designed for 12x18 inch printing. Click to download and print at your local print shop. I used Staples. Additionally, you can find high quality [VFR Charts](https://www.faa.gov/air_traffic/flight_info/aeronav/digital_products/vfr/) online. Make sure they are the right aspect ratio for your frame.

- [Charlotte-12x18](./assets/North-Carolina-Map-12x18.pdf)

---

## Assembly Guide

1. **Print and mount your map:**  
   Attach the printed map to your backing board (the paper black backing board is okay) using spray adhesive or double-sided tape. I used tape and attached it to the map on the edges.

2. **Plan LED placement:**  
    This step is important. Before punching holes through the map, I identified the airports I wanted to track and ran [client.py](https://github.com/khurd21/Metar-Map/blob/main/src/metar_map/client.py) directly with the icao code to ensure there is data to collect at said airport. Then I used the hollow punch to punch a hole through the backing board and map. Don't forget to mark the airport code on the back of the hole.

    `NOTE:` I used the 5/32 inch punch. I would practice on a sheet of paper first and test the sizes to see which one you prefer.

3. **Install LEDs:**  
   Insert LEDs from the back and secure with glue or tape. Mark down the LED number and airport code on a sheet of paper or in the [config.yaml](https://github.com/khurd21/Metar-Map/blob/main/src/metar_map/static/config.yaml)

4. **Wire LEDs to Raspberry Pi:**  
   Follow your LED strip’s wiring diagram. Connect data, power, and ground. Because I wanted a thin frame, I soldered the data, power and ground wires directly to the raspberry pi. For the data pin, I used GPIO 18 (pin 12).

   See an example [pinout](https://pinouts.vercel.app/board/raspberry-pi-zero-2-w) for where to attach the 5V, GND, and data pin.

5. **Mount Raspberry Pi:**  
   Secure the Pi to the back of the board. I used tape, but it would probably be ideal to finish it off with a stronger adhesive like hot glue.

6. **Power up and test:**  
   Connect power and run the Metar Map software.

---

## Software Setup

See the [README](../README.md) for instructions on installing and configuring the Metar Map software.

---

## Configuration

Customize your LED colors, blink patterns, and airport list in the `config.yaml` file.

---

## Troubleshooting

- **LEDs not lighting up?** Double-check wiring and power supply.
- **Wrong colors?** Verify your configuration and LED type.
- **Software errors?** Check the logs and ensure dependencies are installed.

---

Happy building!  
If you have questions or want to share your build, open an issue or start a discussion.

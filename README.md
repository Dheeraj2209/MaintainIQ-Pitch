# MaintainIQ

**Predictive maintenance for rotating machines.**
Know which machine will fail, roughly when, and what to do about it before it stops your line.

Prepared by **Dheeraj Rajanala** and **Aryan Nukala** · Instructor: **Sasirekha GVK**

Source code: **[github.com/Dheeraj2209/MaintainIQ](https://github.com/Dheeraj2209/MaintainIQ)**

## Demo video (2½ min)

[![Watch the MaintainIQ demo](4_Demo_Video/thumbnail.jpg)](4_Demo_Video/MaintainIQ_Demo.mp4)

**[▶ Watch the demo](4_Demo_Video/MaintainIQ_Demo.mp4)** (MP4, 1080p, with narration and captions) · [narration script](4_Demo_Video/narration.md)

A real bearing that was run to failure on a test rig is replayed through the live product at 60× speed. You watch MaintainIQ learn its baseline, forecast its remaining life, raise and explain the alert, page the team, and close the loop with a work order and a health reset.

![Title slide](3_Images/slide_previews/s01.png)

## Documents

| | |
|---|---|
| **Pitch deck** (17 slides) | [PDF](1_Presentation/MaintainIQ_Pitch_Deck.pdf) · [editable PowerPoint](1_Presentation/MaintainIQ_Pitch_Deck.pptx) |
| **Results summary** (2 pages): why a 2-hour horizon, how the model works, the results | [PDF](2_Product_Document/MaintainIQ_Results_Summary.pdf) |
| **How to use the product** (3 pages) | [PDF](2_Product_Document/MaintainIQ_User_Guide.pdf) |
| **Product document** (detailed, 44 pages) | [PDF](2_Product_Document/MaintainIQ_Product_Document.pdf) |
| **Demo video** (2½ min) | [MP4](4_Demo_Video/MaintainIQ_Demo.mp4) · [narration script](4_Demo_Video/narration.md) |

## Results

Tested on bearings the model had never seen (leave-one-bearing-out, 9,216 snapshots):

- **15 of 15** failing bearings received a warning before they failed: 10 inside the 2-hour window, 5 even earlier
- **ROC AUC 81%**, and 72% of warnings are real
- Remaining-life estimate within about **31 minutes** on average
- **400 false alarms**, against 1,161 (gradient boosting) and 1,468 (XGBoost) on the same test

![Results](3_Images/slide_previews/s08.png)

## The product

| | |
|---|---|
| ![Dashboard](3_Images/product_screenshots/dashboard.jpg) | ![Why this alert](3_Images/product_screenshots/alert_why.jpg) |
| Fleet dashboard | Every alert explains itself |

More: [`3_Images/product_screenshots`](3_Images/product_screenshots) (dashboard, alerts, machine page, phone view) and [`3_Images/bearings_and_test_rig`](3_Images/bearings_and_test_rig).

## Credits

- Ball bearing photograph (title and closing slides): *"1950s ball bearing 129 HA by Swedish company SKF made in Sweden"* by R. Henrik Nilsson, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), via [Wikimedia Commons](https://commons.wikimedia.org/w/index.php?curid=179381706).
- Test-rig and failed-bearing photographs, and the vibration data the model is trained on: [XJTU-SY Rolling Element Bearing Accelerated Life Test Datasets](https://biaowang.tech/xjtu-sy-bearing-datasets/), Xi'an Jiaotong University and Changxing Sumyoung Technology.
- Statistics on slide 2: Siemens, *The True Cost of Downtime 2024*; EPRI (1982) and IEEE-IAS (1985) motor reliability surveys.

## Fonts

The PowerPoint uses Zodiak, Synonym and JetBrains Mono. On a computer without them PowerPoint substitutes another font, so use the PDF copy to see the slides exactly as designed.

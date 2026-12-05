# 🇮🇳 bharat-utils

**भारतीय विकासकांसाठी छोटे, कोणत्याही बाह्य पॅकेजशिवाय चालणारे सहाय्यक.** PAN, GSTIN, IFSC, UPI आणि आधार यांचे स्वरूप तपासा, रक्कम ₹ मध्ये लाख आणि कोटी पद्धतीने मांडा, भारतीय आर्थिक वर्ष हाताळा, आणि आणखी काही.

[![CI](https://github.com/Yogeshwaran73/bharat-utils/actions/workflows/ci.yml/badge.svg)](https://github.com/Yogeshwaran73/bharat-utils/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)

भाषा: [English](README.md) · मराठी

> 🙌 **पहिल्यांदा योगदान देत आहात? स्वागत आहे.** खालील प्रत्येक फंक्शन एक छोटे, स्वतंत्र [good first issue](https://github.com/Yogeshwaran73/bharat-utils/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) आहे. बहुतेक १०–२० मिनिटांत होतात. [CONTRIBUTING.md](CONTRIBUTING.md) पाहा.

## स्थापित करा

```bash
npm install bharat-utils
```

## वापर

```ts
import { isValidPincode, isValidPAN, formatINR, getFinancialYear } from "bharat-utils";

isValidPincode("110001");          // true
isValidPAN("ABCDE1234F");          // true
formatINR(1234567);                // "₹12,34,567.00"
getFinancialYear(new Date());      // "FY 2026-27"
```

## फंक्शन्स

| फंक्शन | काय करते | स्थिती |
|---|---|---|
| `isValidPincode` | ६ अंकी भारतीय पिन कोड तपासा | ✅ पूर्ण |
| `isValidPAN` | PAN कार्डचे स्वरूप तपासा | 🚧 [#1](https://github.com/Yogeshwaran73/bharat-utils/issues/1) |
| `isValidGSTIN` | चेकसमसह GST क्रमांक तपासा | 🚧 [#2](https://github.com/Yogeshwaran73/bharat-utils/issues/2) |
| `isValidIFSC` | बँकेचा IFSC कोड तपासा | 🚧 [#3](https://github.com/Yogeshwaran73/bharat-utils/issues/3) |
| `isValidIndianMobile` | भारतीय मोबाइल क्रमांक तपासा | 🚧 [#4](https://github.com/Yogeshwaran73/bharat-utils/issues/4) |
| `isValidAadhaar` | Verhoeff चेकसमसह आधारचे स्वरूप तपासा | 🚧 [#5](https://github.com/Yogeshwaran73/bharat-utils/issues/5) |
| `isValidUPI` | UPI आयडीचे स्वरूप तपासा | 🚧 [#6](https://github.com/Yogeshwaran73/bharat-utils/issues/6) |
| `isValidVehicleNumber` | वाहन नोंदणी क्रमांक तपासा | 🚧 [#7](https://github.com/Yogeshwaran73/bharat-utils/issues/7) |
| `isValidVoterID` | मतदार ओळखपत्र (EPIC) चे स्वरूप तपासा | 🚧 [#8](https://github.com/Yogeshwaran73/bharat-utils/issues/8) |
| `isValidTAN` | TAN चे स्वरूप तपासा | 🚧 [#9](https://github.com/Yogeshwaran73/bharat-utils/issues/9) |
| `isValidCIN` | कंपनी CIN चे स्वरूप तपासा | 🚧 [#10](https://github.com/Yogeshwaran73/bharat-utils/issues/10) |
| `isValidHSN` | HSN/SAC कोडचे स्वरूप तपासा | 🚧 [#11](https://github.com/Yogeshwaran73/bharat-utils/issues/11) |
| `formatINR` | संख्या भारतीय रुपयांत मांडा | 🚧 [#12](https://github.com/Yogeshwaran73/bharat-utils/issues/12) |
| `toLakhCrore` | संख्या लाख/कोटी शब्दांत बदला | 🚧 [#13](https://github.com/Yogeshwaran73/bharat-utils/issues/13) |
| `numberToWordsIndian` | संख्या शब्दांत (भारतीय पद्धत) | 🚧 [#14](https://github.com/Yogeshwaran73/bharat-utils/issues/14) |
| `toDevanagariDigits` | 0-9 अंक देवनागरी अंकांत बदला | 🚧 [#15](https://github.com/Yogeshwaran73/bharat-utils/issues/15) |
| `fromDevanagariDigits` | देवनागरी अंक 0-9 मध्ये बदला | 🚧 [#16](https://github.com/Yogeshwaran73/bharat-utils/issues/16) |
| `formatIndianMobile` | भारतीय मोबाइल क्रमांक सुवाच्य रूपात दाखवा | 🚧 [#17](https://github.com/Yogeshwaran73/bharat-utils/issues/17) |
| `maskAadhaar` | दाखवताना आधार क्रमांक झाका | 🚧 [#18](https://github.com/Yogeshwaran73/bharat-utils/issues/18) |
| `maskPAN` | दाखवताना PAN क्रमांक झाका | 🚧 [#19](https://github.com/Yogeshwaran73/bharat-utils/issues/19) |
| `formatIndianDate` | तारखा DD/MM/YYYY स्वरूपात मांडा | 🚧 [#20](https://github.com/Yogeshwaran73/bharat-utils/issues/20) |
| `STATES` | भारतीय राज्ये आणि केंद्रशासित प्रदेशांची यादी | 🚧 [#21](https://github.com/Yogeshwaran73/bharat-utils/issues/21) |
| `getStateFromGSTIN` | GSTIN वरून राज्याचे नाव काढा | 🚧 [#22](https://github.com/Yogeshwaran73/bharat-utils/issues/22) |
| `getStateFromVehicleNumber` | वाहन क्रमांकावरून राज्य काढा | 🚧 [#23](https://github.com/Yogeshwaran73/bharat-utils/issues/23) |
| `getBankFromIFSC` | IFSC उपसर्गावरून बँकेचे नाव काढा | 🚧 [#24](https://github.com/Yogeshwaran73/bharat-utils/issues/24) |
| `toIST` | Date ला IST ISO मजकुरात बदला | 🚧 [#25](https://github.com/Yogeshwaran73/bharat-utils/issues/25) |
| `getFinancialYear` | भारतीय आर्थिक वर्षाचे लेबल काढा | 🚧 [#26](https://github.com/Yogeshwaran73/bharat-utils/issues/26) |
| `getFYQuarter` | भारतीय आर्थिक वर्षातील तिमाही काढा | 🚧 [#27](https://github.com/Yogeshwaran73/bharat-utils/issues/27) |

## गोपनीयता

येथील प्रत्येक तपासणी **स्थानिक स्वरूप-तपासणी** आहे. काहीही कुठेही पाठवले जात नाही, आणि PAN, आधार किंवा GSTIN खरोखर अस्तित्वात आहे का हे तपासले जात नाही. चाचण्यांमध्ये किंवा issues मध्ये खरी वैयक्तिक ओळख क्रमांके कधीही टाकू नका.

## योगदान

तुमची मदत हवी आहे. [CONTRIBUTING.md](CONTRIBUTING.md) वाचा, एखादे खुले issue निवडा, आणि PR पाठवा.

## योगदानकर्ते

योगदान दिलेल्या सर्वांचे आभार. ✨

<a href="https://github.com/Yogeshwaran73/bharat-utils/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Yogeshwaran73/bharat-utils" />
</a>

## परवाना

MIT

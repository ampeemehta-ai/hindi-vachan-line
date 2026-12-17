Hindi Vachan Line PWA v1.0

इस पैकेज में पुराने v0.9 ऐप की मुख्य सुविधाएँ सुरक्षित रखी गई हैं: PDF.js पेज व्यू, हिंदी Tesseract OCR, पूरे PDF का OCR, पेज टेक्स्ट संपादन/सुधार, IndexedDB में प्रगति, TXT/JSON बैकअप और Browser Speech Synthesis वाचन।

नया: Hindi Vachan Line नाम/आइकॉन, PWA manifest, 192/512 आइकॉन, service worker, install prompt और 35 पेज का सामान्य listening session (अधिकतम 50 पेज)। आखिरी पढ़ा पेज स्थानीय रूप से याद रखा जाता है।

महत्वपूर्ण: PWA इंस्टॉल करने के लिए इस फोल्डर को HTTPS वेबसाइट पर होस्ट करना होगा (या localhost पर टेस्ट करें)। ZIP को सीधे खोलने से Install App सुविधा उपलब्ध नहीं होगी। OCR के लिए Tesseract.js और Hindi trained data CDN से आते हैं, इसलिए पहली बार OCR के लिए इंटरनेट आवश्यक है।

Windows: HTTPS URL को Microsoft Edge में खोलें > Install app विकल्प चुनें > Windows Start/Desktop shortcut बनाएँ।
Android: Chrome में HTTPS URL खोलें > मेनू > Install app / Add to Home screen।

डेटा: OCR टेक्स्ट IndexedDB में उसी डिवाइस/ब्राउज़र प्रोफाइल में सुरक्षित रहता है। डिवाइस बदलने से पहले JSON backup export करें और दूसरे डिवाइस पर import करें।

यह build अभी स्थानीय परीक्षण पैकेज है; इसे किसी सार्वजनिक वेबसाइट पर deploy नहीं किया गया है।

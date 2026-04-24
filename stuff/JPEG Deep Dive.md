# JPEG Deep Dive 🧩

## 🧱 Structure

SOI
APP0 / APP1 (metadata)
DQT / DHT
SOS (image data)
EOI

---

## 🧾 Metadata regions

- EXIF → camera data
- XMP → structured metadata
- IPTC → publishing info

---

## 🧠 Forensics signals

- recompression artifacts
- double JPEG compression
- metadata inconsistencies
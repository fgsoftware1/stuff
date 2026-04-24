# PNG Deep Dive 🧩

## 🧱 Structure
Signature  
Chunks  
├── IHDR  
├── IDAT (multiple)  
├── optional chunks  
└── IEND

---

## 📦 Important chunks

| Chunk  | Purpose               |
| ------ | --------------------- |
| IHDR   | image metadata        |
| IDAT   | compressed pixel data |
| tEXt   | text metadata         |
| iTXt   | structured metadata   |
| zTXt   | compressed metadata   |
| custom | vendor / AI / ...     |

---

## 🕳️ Forensic interest

- Custom chunks may hide data
- Multiple IDAT chunks are normal(this may be the normal case if yous strip teh file)
- Metadata can persist after edits


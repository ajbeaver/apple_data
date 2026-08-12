# Apple Device Identifiers

A comprehensive, open-source JSON dataset of Apple device identifiers, including A-Numbers, EMC codes, and marketing names.

## Why This Exists

This dataset was created because existing public sources were outdated, incomplete, or missing critical identifiers for newer devices (2024–2026) and legacy hardware (1999–2006). This repository provides a single, maintained source of truth for developers needing accurate device data.

## Data Format

The file `apple_data.json` contains a single JSON object. Each key is a **Model Identifier** (e.g., `MacBookPro14,1`), and the value is an object with the following fields:

```json
{
  "ModelIdentifier": {
    "name": "Marketing Name",
    "a_number": "A-Number or null",
    "emc": "EMC Code or null",
    "apple_id": "Apple Product ID"
  }
}
```

- **name**: The official marketing name (e.g., "MacBook Air (M1, 2020)").
- **a_number**: The physical A-Number printed on the device (e.g., "A2179"). Set to `null` if not available (common for pre-2006 devices).
- **emc**: The EMC code (e.g., "3302"). Set to `null` if not available.
- **apple_id**: The Apple Product ID, usually matching the Model Identifier.

## Coverage

- **Macs**: 1999–2026 (iMac, MacBook, Pro, Air, Mini, Studio, Pro, Power Mac)
- **Mobile**: 2007–2026 (iPhone, iPad, Apple Watch)
- **Other**: 2007–2024 (Apple TV, HomePod)
- **Legacy**: Pre-Intel PowerPC models with available identifiers.

## License

MIT License. Free to use, modify, and distribute.

# Adding laws to the Law Library

The Law Library reads its entries from `laws.json` in the repository root. It supports live searching by title, law number, summary, and status.

Add each approved, publicly publishable law as an object in the JSON array:

```json
[
  {
    "number": "Law 001",
    "title": "Example law title",
    "summary": "A short public summary of the law.",
    "status": "In force",
    "url": "https://example.com/official-law-text"
  }
]
```

Replace the example values with the actual approved information. The `url` field is optional; omit it if there is no public full-text link. Keep valid JSON (double quotes, commas between objects). The portal currently contains an empty array because no law text has been entered into this library yet. No laws have been invented or added on your behalf.

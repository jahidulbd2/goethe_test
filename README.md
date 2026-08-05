# Goethe A2 Hören Practice System — Version 1.1

Professional browser-based practice system for **Goethe-Zertifikat A2 Hören**.

## Key Changes in v1.1
- **Teil → Modelltest** hierarchy (select Teil first, then Modelltests under it)
- **Strict Audio Play Limit** — once the set limit (1 or 2) is reached, audio cannot be played again

## Features

### Admin Panel
- Password login (default: `admin123`)
- Select **Teil** first → then create/manage Modelltests under that Teil
- Question CRUD with Image & Audio upload
- Options A/B/C + Correct answer + Explanation
- Audio Play Limit (1 or 2)
- Preview Test
- JSON Export / Import

### Student Test
- Select **Teil** first → then choose Modelltest of that Teil
- Timer + Progress Bar + Prev/Next
- **Strict** Audio Play Limit enforcement
- Submit → Detailed Result with re-listen (unlimited in review)

## How to Run
Open `index.html` in browser, or:
```bash
npx serve .
```

## Default Admin Password
`admin123`

Data stored in browser localStorage. Use JSON Export for backup.

# Cleaning Log
- Initial rows: 6 | Final rows: 5 (1 duplicate removed)
- Date format: YYYY-MM-DD
- Flagged row: ORD-1005 (invalid date 32/13/2026)

1. Trimmed extra spaces from names and emails.
2. Removed duplicate ORD-1001 row.
3. Lowercased emails and fixed status typos (complted -> completed, cancled -> cancelled).
4. Standardized phones to +92-XXX-XXXXXXX; blank set to unknown.
5. Standardized dates to YYYY-MM-DD; flagged 32/13/2026 as invalid_date.
6. Fixed item typos (Wireles Mouse -> Wireless Mouse, Mechanicl Keybord -> Mechanical Keyboard, Laptop Stnd -> Laptop Stand).
7. Converted amounts to clean integer amount_pkr.

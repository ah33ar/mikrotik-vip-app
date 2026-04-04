Create a complete Android application using Kotlin (preferred) or Java in Android Studio.

The app is for MikroTik User Manager voucher card generation and printing.

Main requirements:

1. Login / Settings Screen:
- Input MikroTik Router IP
- API Port (default 8728)
- Username & Password
- Connect via MikroTik API
- Save credentials locally (SharedPreferences)

2. Dashboard:
- Buttons:
  - Generate Users
  - View Users
  - Print Cards
  - Settings

3. User Generation:
- Generate bulk users (e.g. 10, 50, 100)
- Custom username format (random / prefix)
- Password auto or same as username
- Assign profile (speed/limit/time)
- Store generated users locally (SQLite or Room)

4. Card Design:
- Create printable voucher cards
- Each card includes:
  - Username
  - Password
  - Profile details
  - Expiry or validity
- Support Arabic language (RTL layout)
- Custom logo upload
- Modern UI (green + neon blue theme)

5. Printing:
- Export cards to PDF
- Print via Bluetooth printer
- Support A4 layout (grid format)
- Option: 2x5 or 3x4 cards per page

6. MikroTik Integration:
- Use MikroTik API (port 8728)
- Add users directly to User Manager or Hotspot
- Handle connection errors

7. UI/UX:
- Responsive design for mobile
- Clean Material Design
- Dark mode support

8. Permissions:
- Internet
- Bluetooth
- Storage (for saving PDFs)

9. Libraries:
- Retrofit or Ktor (API handling)
- Room (local database)
- iText or PdfDocument for PDF generation

10. Extra Features:
- Search users
- Delete users
- Export user list
- Backup & restore data

Project structure:
- MVVM architecture
- Separate layers (UI, ViewModel, Repository, API)

Output:
- Full Android Studio project
- Well-commented code
- Ready to build APK

Bonus:
- Add sample UI preview screenshots
- Provide step-by-step setup instructions

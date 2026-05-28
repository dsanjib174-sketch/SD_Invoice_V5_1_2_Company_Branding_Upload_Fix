# SD Invoice V5.1.2 Company Branding Upload Fix

Fixed:
- Company/Profile page now clearly shows company registration fields
- Company Logo upload option added
- Digital Signature upload option added
- Payment QR upload option added
- Branding preview added
- Invoice print shows uploaded logo, signature and QR
- Header remains SMART DADA SOLUTION with version V5.1.2

Login:
Client: demo@sdinvoice.com / admin / 1234
Superadmin: superadmin@sdinvoice.com / superadmin / admin123

Required Environment Variables:
SECRET_KEY=sdinvoice123
DATABASE_URL=External PostgreSQL Database URL

Build Command:
pip install -r requirements.txt

Start Command:
gunicorn app:app

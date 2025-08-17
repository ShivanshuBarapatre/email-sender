📧 Email Sender

A simple yet powerful Python-based email automation tool that allows you to send emails to one or multiple recipients.
This project uses SMTP and can be customized with useful features like attachments, logging, and CC/BCC support.

🚀 Features

✅ Send emails to multiple recipients at once

✅ Uses secure App Passwords for Gmail authentication

✅ Supports plain text email body

✅ Error handling for failed deliveries

✅ Simple and lightweight — no heavy dependencies

📂 Project Structure
email-sender/
│
├── email_sender.py     # Main Python script
├── README.md           # Documentation

⚙️ Requirements

Python 3.7+

Gmail account with 2-Step Verification enabled

App Password generated for your Gmail (not your regular password)

🛠️ Setup & Usage
1. Clone the Repository
git clone https://github.com/ShivanshuBarapatre/email-sender.git
cd email-sender

2. Edit the Script

Open email_sender.py and replace:

sender_address = "your_email@gmail.com"
passwd = "your_16_char_app_password"

3. Run the Script
python email_sender.py

📌 Example
recepients = ["test1@gmail.com", "test2@gmail.com"]
subject = "Hello from Python"
body = "This is a test email sent using Python!"

🔒 Security Notes

Never share your Gmail App Password publicly

Do not commit your password directly in code (use .env file if possible)

Always use App Passwords instead of your real Gmail password

📈 Future Improvements

📎 Add attachment support (PDF, Images, etc.)

📊 Add email sending logs

🎨 Add a GUI version using Tkinter or Streamlit

🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you’d like to change.
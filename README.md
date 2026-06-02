 App - Password Generator App

A modern and responsive Password Generator built with React, Vite, and Tailwind CSS. Generate secure passwords instantly with customizable length, numbers, and special characters, and copy them to your clipboard with a single click.

🚀 Features
Generate random secure passwords
Adjustable password length (6–100 characters)
Option to include:
Numbers (0-9)
Special Characters (!@#$%^&*()<>?:)
One-click copy to clipboard
Responsive and clean UI
Built using React Hooks:
useState
useEffect
useCallback
useRef
🛠️ Tech Stack
React.js
Vite
Tailwind CSS
JavaScript (ES6+)


# Folder Structure
<img width="238" height="439" alt="Screenshot 2026-06-02 180405" src="https://github.com/user-attachments/assets/7cf012e0-2788-46ef-9790-80188e2e94b0" />



🧠 Concepts Used
useState
Used to manage:

Password length
Number toggle
Character toggle
Generated password
useEffect

# Frontend UI demo

<img width="720" height="275" alt="Screenshot 2026-06-02 180625" src="https://github.com/user-attachments/assets/783b2639-42ee-4a25-812b-c0019e4dc518" />




Automatically generates a new password whenever settings change.

useCallback

Optimizes function recreation and improves performance.

useRef

References the password input field for clipboard copy functionality.

🔒 Password Generation Logic
Create a base character set containing alphabets.
Append numbers if enabled.
Append special characters if enabled.
Generate random characters based on selected length.
Display the generated password.
Allow users to copy it directly to clipboard.

🎯 Future Improvements
Password strength indicator
Show/Hide password option
Exclude similar characters (O, 0, l, 1)
Dark/Light mode toggle
Password history
Download password as text file


👨‍💻 Author
Sunil Kumar Gupta


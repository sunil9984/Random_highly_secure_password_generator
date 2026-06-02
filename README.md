<img width="948" height="1328" alt="image2" src="https://github.com/user-attachments/assets/f4868294-241a-478a-b9bc-1b9b7881e25c" />🔐 Password Generator App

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


🧠 Concepts Used
useState
Used to manage:

Password length
Number toggle
Character toggle
Generated password
useEffect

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


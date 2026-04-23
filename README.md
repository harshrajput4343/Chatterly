# ChaiHQ

A modern microblogging application built with Django, featuring a sleek, premium frontend inspired by the Meta Store design system (Dolly).

## Features

- **User Authentication:** Registration, login, and secure sessions.
- **Feed:** A visually appealing feed of posts from users.
- **Create & Edit Posts:** Share text and image posts.
- **Modern UI:** Custom Meta Store inspired design system using CSS variables, frosted glass navigation, smooth transitions, and responsive grid layouts.
- **Fully Responsive:** Optimized for both desktop and mobile viewing with a mobile-specific off-canvas navigation menu.

## Technologies Used

- **Backend:** Django (Python)
- **Database:** SQLite (default for development)
- **Frontend:** HTML, CSS (Custom Meta Store design system), JavaScript
- **Styling Highlights:** Custom UI components without relying on external libraries like Bootstrap or Tailwind, utilizing the full power of modern CSS (`backdrop-filter`, `CSS Variables`, `flexbox`, `grid`).

## Installation and Setup

To run this project locally, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd "Django Project"
   ```

2. **Create a virtual environment:**
   ```bash
   python -m venv .venv
   ```

3. **Activate the virtual environment:**
   - On Windows:
     ```bash
     .venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source .venv/bin/activate
     ```

4. **Install the dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

5. **Navigate to the main project directory:**
   ```bash
   cd chaiheadq
   ```

6. **Apply the migrations:**
   ```bash
   python manage.py migrate
   ```

7. **Create a superuser (optional):**
   ```bash
   python manage.py createsuperuser
   ```

8. **Run the development server:**
   ```bash
   python manage.py runserver
   ```

9. **Open your browser:**
   Visit `http://127.0.0.1:8000/` to access the application.

## Design System Note

The styling of this application was specifically crafted to match Meta's "Dolly" design system. It uses:
- Custom font stacks that fallback gracefully.
- Consistent whitespace and 8px baseline grid rules.
- Pure CSS styling for components like pill buttons, elevated cards with dual shadows, and translucent top navigation.

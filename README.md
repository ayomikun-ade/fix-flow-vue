# FixFlow - Ticket Management System

✨ A modern, intuitive ticketing system built with Vue 3 and TypeScript, designed to streamline issue resolution and enhance team productivity. Track, manage, and resolve support tickets effortlessly with a user-friendly interface and robust features.

## Features

- **User Authentication**: Secure registration and login processes for users.
- **Dashboard Overview**: A personalized dashboard providing key statistics and a summary of tickets.
- **Ticket Creation & Management**: Easily create, view, edit, and delete support tickets.
- **Ticket Status & Priority**: Assign statuses (Open, In Progress, Closed) and priorities (Low, Medium, High, Urgent) to tickets for better organization.
- **Ticket Search & Filtering**: Quickly find specific tickets using search functionality.
- **Interactive Charts**: Visualize ticket distribution and trends with interactive bar charts on the dashboard.
- **Responsive Design**: A seamless experience across various devices and screen sizes.
- **Form Validation**: Robust client-side validation for all forms using Zod and Vee-Validate.
- **Toast Notifications**: User-friendly feedback for actions like login, signup, and ticket operations.

## Technologies Used

| Technology   | Description                                             | Link                                               |
| :----------- | :------------------------------------------------------ | :------------------------------------------------- |
| Vue.js       | Progressive JavaScript framework for building UIs.      | [Vue.js](https://vuejs.org/)                       |
| TypeScript   | Superset of JavaScript that adds static typing.         | [TypeScript](https://www.typescriptlang.org/)      |
| Vite         | Next Generation Frontend Tooling.                       | [Vite](https://vitejs.dev/)                        |
| Tailwind CSS | A utility-first CSS framework for rapid UI development. | [Tailwind CSS](https://tailwindcss.com/)           |
| Shadcn-vue   | UI component library for Vue.                           | [Shadcn-vue](https://www.shadcn-vue.com/)          |
| Vee-Validate | Form validation library for Vue.js.                     | [Vee-Validate](https://vee-validate.logaretm.com/) |
| Zod          | TypeScript-first schema declaration and validation.     | [Zod](https://zod.dev/)                            |
| Unovis       | Modular data visualization library.                     | [Unovis](https://unovis.dev/)                      |
| Vue Router   | Official routing library for Vue.js.                    | [Vue Router](https://router.vuejs.org/)            |
| Vue Sonner   | Toast notifications for Vue.                            | [Vue Sonner](https://vue-sonner.vercel.app/)       |

## Getting Started

Follow these steps to get your development environment set up.

### Installation

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/ayomikun-ade/fix-flow-vue.git
    cd fix-flow-vue
    ```
2.  **Install Dependencies**:
    The project uses `pnpm` for package management. If you don't have `pnpm` installed, you can install it globally:
    ```bash
    npm install -g pnpm
    ```
    Then install the project dependencies:
    ```bash
    pnpm install
    ```
3.  **Run the Development Server**:
    ```bash
    pnpm dev
    ```
    The application should now be running on `http://localhost:5173` (or another port if 5173 is in use).

### Environment Variables

This project does not currently require any sensitive environment variables for local development beyond what's handled by Vite's build process. All configurations are handled client-side or mocked.

## Usage

Once the application is running, you can interact with it through your web browser.

1.  **Home Page**:
    Navigate to `http://localhost:5173`. You'll see the landing page with an overview of FixFlow's features.

2.  **Sign Up for an Account**:
    Click "Get Started" or navigate to `/auth/signup`. Fill in your full name, email, and password to create a new account.
    Upon successful registration, you will be redirected to the Dashboard.

3.  **Log In**:
    If you already have an account, click "Log In" or navigate to `/auth/login`. Enter your registered email and password.
    For testing purposes, you can use the following credentials:

    - **Email**: `test@example.com`
    - **Password**: `test123`
      Upon successful login, you will be redirected to the Dashboard.

4.  **Dashboard**:
    The dashboard provides a summary of your tickets, including total, open, in-progress, and closed tickets. It also features a bar chart for ticket analysis.

5.  **Ticket Management**:
    Navigate to the "Tickets" page.
    - **Create a New Ticket**: Click the "Create Ticket" button, fill in the title, description, status, and priority, then click "Create Ticket".
    - **View Tickets**: All your created tickets will be displayed as cards.
    - **Edit a Ticket**: Click the "Edit" button on a ticket card to modify its details.
    - **Delete a Ticket**: Click the "Delete" button on a ticket card. A confirmation dialog will appear before permanent deletion.
    - **Search Tickets**: Use the search bar to filter tickets by title, description, or status.

## Contributing

We welcome contributions to FixFlow! To contribute, please follow these guidelines:

- Fork the repository.
- Create a new branch for your feature or bug fix: `git checkout -b feature/your-feature-name`.
- Make your changes and ensure they adhere to the project's coding style.
- Commit your changes with a clear and concise message: `git commit -m "feat: Add new feature for X"`.
- Push your branch to your forked repository: `git push origin feature/your-feature-name`.
- Open a pull request to the `main` branch of this repository.

## License

This project is licensed under the MIT License.

## Author Info

Meeee

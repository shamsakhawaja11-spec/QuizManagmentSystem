# 📝 Quiz Management System

A web-based Quiz Management System built with **ASP.NET Core** designed to streamline online assessments. It allows administrators to create dynamic quizzes, manage questions, and track user performance, while providing an intuitive interface for students to take exams.

## 🚀 Key Features

*   **Role-Based Access Control:** Separate dashboards for Admins (create quizzes, view reports) and Students (take quizzes).
*   **Dynamic Quiz Builder:** Supports multiple question types including Multiple Choice (MCQs), True/False, and Short Answer.
*   **Automated Evaluation:** Instant grading, score calculation, and performance analytics upon quiz submission.
*   **Timer & Security:** Configurable time limits per quiz to ensure fair examination conditions.
*   **Result History:** Students can track their past quiz attempts and review correct answers.

## 🛠️ Tech Stack

*   **Backend:** ASP.NET Core 8.0 (MVC / Web API)
*   **Database:** Microsoft SQL Server / Entity Framework Core
*   **Frontend:** Bootstrap 5, HTML5, CSS3, JavaScript / Razor Views
*   **Authentication:** ASP.NET Core Identity

## 💻 Getting Started

Follow these steps to run the project locally on your machine.

### Prerequisites
*   [.NET 8.0 SDK](https://microsoft.com)
*   [SQL Server Express](https://microsoft.com)
*   Visual Studio 2022 or VS Code

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone github.com
   ```

2. **Update the Connection String:**
   Open `appsettings.json` and update the `DefaultConnection` string to match your local SQL Server instance.

3. **Apply Database Migrations:**
   Run the following command in the Package Manager Console or your terminal:
   ```bash
   dotnet ef database update
   ```

4. **Run the Application:**
   ```bash
   dotnet run
   ```
   Open `https://localhost:5001` in your browser to view the application.

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

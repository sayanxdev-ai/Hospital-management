# MediConnect – Hospital Management System

MediConnect is a web-based hospital management platform designed to simplify access to medical resources, medicine information, blood availability, and patient-related management. It brings essential healthcare resources together through a modern and user-friendly interface.

**GitHub Repository:** https://github.com/sayanxdev-ai/Hospital-management

## About the Project

**MediConnect** is a hospital management web application developed to provide an organized platform for managing and accessing healthcare-related information.

Finding medicine availability, locating blood groups, and handling patient-related information can be challenging when these resources are managed separately. MediConnect aims to bring these services together in one platform.

The application includes medicine search, blood bank information, medical supply management, and patient status management. It also provides separate access for users and authorized staff.

## Technologies Used

| Technology | Application in the Project |
|---|---|
| Next.js 15 | Application framework and page routing. |
| React 19 | Component-based user interface. |
| TypeScript | Type-safe application development. |
| Tailwind CSS | Responsive styling and layouts. |
| Recharts | Data visualization and charts. |
| React Hook Form | Form handling. |
| Lucide React | Interface icons. |
| XLSX | Spreadsheet data handling. |
| Node.js & npm | Development environment and package management. |
| Git & GitHub | Version control and repository hosting. |

## Problem Statement

Hospitals and healthcare facilities handle different types of information, including medicine availability, blood stock, medical supplies, and patient records.

Managing these resources separately can make information difficult to access and organize. MediConnect addresses this challenge by providing a centralized interface where users can explore medical resources and authorized staff can access management-related functionality.

## Key Features

**Medicine Search:** Allows users to search medicines by name, generic name, and category. It includes availability filters, prescription information, pricing, and stock details.

**Blood Bank Management:** Displays blood groups, availability status, registered blood bank information, and blood request functionality.

**Medical Supplies:** Provides a dedicated section for exploring essential medical supplies and their availability.

**Patient Management:** Includes a staff-oriented interface for accessing patient records, admission status, and discharge-related information.

**User Authentication:** Provides a login and registration interface with access control for protected sections.

**Dashboard and Analytics:** The application includes dashboard-oriented components and data visualization to organize management information.

## Project Architecture

MediConnect follows a component-based architecture using Next.js and React. The homepage is assembled from reusable components such as `HomeHero`, `StatsBar`, `FeatureCards`, `BloodGroupGrid`, and `QuickSearch`. Application pages and supporting functionality are organized inside the `src` directory.

The project uses TypeScript for application logic and Tailwind CSS for styling. Its current implementation includes predefined medicine and blood bank data, along with browser-side request and activity handling. Live hospital database connectivity and verified real-time inventory integration should be treated as future enhancements.

## Project Structure

```text
Hospital-management/
│
├── public/
│
├── src/
│   ├── app/
│   │   ├── home-page/
│   │   │   └── components/
│   │   │       ├── HomeHero.tsx
│   │   │       ├── StatsBar.tsx
│   │   │       ├── FeatureCards.tsx
│   │   │       ├── BloodGroupGrid.tsx
│   │   │       └── QuickSearch.tsx
│   │   │
│   │   ├── admin-dashboard/
│   │   └── ...
│   │
│   ├── lib/
│   └── ...
│
├── package.json
├── next.config.mjs
├── tailwind.config.js
├── tsconfig.json
├── postcss.config.js
└── README.md
```

## Installation and Setup

Make sure Node.js, npm, and Visual Studio Code are installed.

Clone the repository:

```bash
git clone https://github.com/sayanxdev-ai/Hospital-management.git
```

Open the project folder:

```bash
cd Hospital-management
```

Install the required dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:4028
```

To create a production build, run:

```bash
npm run build
```

## Learning Outcomes

Developing MediConnect provides practical experience in Next.js application development, React components, TypeScript, responsive UI design, form handling, application routing, dashboard development, data visualization, and frontend state management.

## Future Enhancements

Future improvements may include database integration, real-time medicine and blood inventory updates, secure staff authentication, advanced patient record management, appointment scheduling, hospital administration tools, and detailed analytics.

## Developer Information

**Project Name:** MediConnect  
**Project Type:** Hospital Management Web Application  
**Framework:** Next.js  
**Frontend:** React, TypeScript, Tailwind CSS  
**Repository:** https://github.com/sayanxdev-ai/Hospital-management

**GitHub Profile:** https://github.com/sayanxdev-ai

## Disclaimer

MediConnect is a software development project intended for educational and demonstration purposes. Medicine stock, blood availability, and hospital information displayed in the current implementation should not be treated as verified real-time medical or emergency information.

## License

Refer to the repository for the applicable license information.

---

**MediConnect — Connecting Healthcare Resources Through Technology.**

Developed by **Sayan Sanatan Karmakar**.

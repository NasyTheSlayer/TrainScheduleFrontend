# 🚄 Train Schedule App

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Chakra UI](https://img.shields.io/badge/Chakra_UI-319795?style=for-the-badge&logo=chakra-ui&logoColor=white)
![React Query](https://img.shields.io/badge/React_Query-FF4154?style=for-the-badge&logo=react-query&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![Prettier](https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

</div>

Web application for viewing and managing train schedules, with a modern interface search and sorting.

- **Live demo:** https://train-schedule-nl.vercel.app
- **Backend:** [NasyTheSlayer/TrainScheduleBackend](https://github.com/NasyTheSlayer/TrainScheduleBackend)

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%">
      <h3>🔐 Authentication</h3>
      <ul>
        <li>Secure login and user registration</li>
        <li>JWT authentication</li>
        <li>Form validation with Zod</li>
      </ul>
    </td>
    <td width="50%">
      <h3>🔍 Search</h3>
      <ul>
        <li>Search by train number, departure and destination</li>
        <li>Sorting by table columns</li>
        <li>Server-side pagination</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>📋 Schedule Management</h3>
      <ul>
        <li>View, add, edit schedules</li>
        <li>Automatic list refresh after every change</li>
        <li>Delete entries</li>
      </ul>
    </td>
    <td width="50%">
      <h3>🎨 Modern Interface</h3>
      <ul>
        <li>Chakra UI components</li>
        <li>Animations and transitions</li>
        <li>Toast notifications for results and errors</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <h3>⚙️ Code Quality</h3>
      <ul>
        <li>Strict TypeScript typing</li>
        <li>Configured ESLint and Prettier</li>
        <li>Shared types for API responses</li>
      </ul>
    </td>
    <td width="50%">
      <h3>🔄 CI/CD</h3>
      <ul>
        <li>ESLint on every push and pull request</li>
        <li>Production build check</li>
        <li>Automatic deployment to Vercel</li>
      </ul>
    </td>
  </tr>
</table>

## 🧩 Technologies

<details>
<summary><b>Frontend Stack</b></summary>

- **Next.js** - React framework with App Router
- **TypeScript** - Typed programming language
- **Chakra UI** - Component library
- **React Query** - Server state management and caching
- **Axios** - HTTP client for API requests
- **Framer Motion** - Library for smooth animations
- **React Hook Form** - Form management and validation
- **Zod** - Typed schema validation
- **React Window** - Virtualization for efficient list rendering

</details>

<details>
<summary><b>Development Tools</b></summary>

- **ESLint** - Static code analysis
- **Prettier** - Code formatting
- **TypeScript** - Strict typing
- **GitHub Actions** - CI/CD automation

</details>

## 🏗️ Project Architecture

```
src/
├── 📁 app/                    # Next.js App Router
│   ├── 🔒 auth/               # Authentication pages
│   ├── 🔍 search/             # Schedule search
│   ├── 📄 page.tsx            # Main page
│   ├── 📐 layout.tsx          # Root layout
│   └── 🔌 providers/          # Context providers
│
├── 📦 components/             # UI components
│   ├── 🧰 feedback/           # Feedback components
│   │   ├── LoadingAnimation.tsx
│   │   └── ErrorDisplay.tsx
│   ├── 🔍 search/             # Search components
│   │   ├── Pagination.tsx
│   │   ├── SearchBar.tsx
│   │   └── SearchForm.tsx
│   │
│   ├── 🚂 trains/             # Train components
│   │   ├── BackgroundTrains/  # Background animation
│   │   │   └── BackgroundTrains.tsx
│   │   │
│   │   ├── TrainCheduleTable/ # Schedule table (alternative)
│   │   │   ├── components/    # Table subcomponents
│   │   │   │   ├── RowRenderer.tsx
│   │   │   │   ├── TableHeader.tsx
│   │   │   │   ├── TableRow.tsx
│   │   │   │   └── SortIcon.tsx
│   │   │   ├── constants/     # Table constants
│   │   │   └── TrainScheduleTable.tsx
│   │   │
│   │   ├── TrainSheduleTable/ # Main schedule table
│   │   │   ├── components/    # Table subcomponents
│   │   │   ├── constants/     # Constants and configuration
│   │   │   └── inerfaces/     # Component types
│   │   │
│   │   ├── TrainSheduleModal/ # Train modal window
│   │   │   ├── components/    # Modal subcomponents
│   │   │   ├── constants/     # Modal constants
│   │   │   └── TrainScheduleModal.tsx
│   │   │
│   │   ├── TrainTable/        # Table component
│   │   │
│   │   └── TrainTrack/        # Train track component
│   │       └── TrainTrack.tsx
│   │
│   └── NavBar.tsx             # Navigation component
│
├── 🌐 contexts/               # React contexts
│   └── auth/                  # Authentication contexts
│       ├── AuthContext.ts     # Auth context
│       ├── AuthProvider.tsx   # Auth provider
│       └── useAuth.ts         # Auth hook
│
├── 🪝 hooks/                  # Custom React hooks
│   └── useTrainSearch.ts      # Search and sorting logic
│
├── 🛠️ libs/                   # Utilities and helpers
│   ├── api.ts                 # API functions
│   ├── axios.ts               # Axios configuration
│   └── validation/            # Validation schemas
│       ├── authSchema.ts      # Auth schema
│       └── trainSheduleSchema.ts # Schedule schema
│
├── 🎭 styles/                 # Styles and themes
│   ├── auth/                  # Authentication styles
│   │   └── inputStyles.ts
│   └── tables/                # Table styles
│       └── buttonStyles.ts
│
└── 📋 types/                  # TypeScript types
    ├── train.ts               # Train data interfaces
    └── api.ts                 # API response types
```

## 🚀 Implementation Features

### Form Management and Validation

Forms use a combination of `React Hook Form` and `Zod` for validation:

```typescript
export const trainScheduleSchema = z
  .object({
    number: z.string().min(3).max(10),
    carrier: z.string().min(1),
    departure: z.string().min(1),
    destination: z.string().min(1),
    departureTime: z.string().min(1),
    arrivalTime: z.string().min(1),
  })
  .refine((data) => data.departure !== data.destination, {
    message: "Destination must be different from departure",
    path: ["destination"],
  });
```

### Performance Optimization

- List virtualization for efficient rendering of large data sets
- Caching and query invalidation with React Query
- Efficient state management using hooks and contexts
- Automatic per-route code splitting by Next.js

### Code Quality and Development Tools

- **ESLint** with extended rules for TypeScript and React
- **Prettier** for unified code formatting
- **CI/CD pipeline** based on GitHub Actions:
  - Automatic production build
  - Code checking with linters

### Animations and Transitions

- Smooth page transitions with Framer Motion
- Micro-animations to improve UX
- Animated backgrounds and interface elements

## 🔧 Running the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/NasyTheSlayer/TrainScheduleFrontend.git
   cd TrainScheduleFrontend
   ```

2. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```

3. Start the local server:
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

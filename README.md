# 🧩 Angular Elements Manager
### Server-Side Rendered Angular App (Add / Remove Elements)

An **Angular application with Server-Side Rendering (Angular Universal)** that demonstrates **component communication, state management, and dynamic list updates** through adding and removing elements.

This project focuses on core Angular concepts such as **component-driven design**, **TypeScript models**, and **clean separation of UI responsibilities**, rather than visual complexity.

---

## 🎯 Project Overview

The application allows users to:
- add elements dynamically,
- remove existing elements,
- and manage a shared list of entries across components.

The logic is split into focused components, making the application easy to reason about and extend.  
Server-side rendering is included to demonstrate understanding of **Angular Universal** and real-world Angular app structure.

---

## ✨ Features

- ✅ Add elements dynamically via a dedicated component
- ✅ Remove elements via a separate component
- ✅ Shared data model (`ElementEntry`)
- ✅ Component-based UI architecture
- ✅ Angular routing
- ✅ Server-side rendering (Angular Universal)
- ✅ Unit test scaffolding for components and models

---

## 🛠️ Tech Stack

- **Angular**
- **TypeScript**
- **Angular Universal (SSR)**
- **HTML & CSS**
- **Karma / Jasmine** (testing setup)

---

## 🚀 Run Locally

### Install dependencies
```bash
npm install
```

### Run client-side (development)
```bash
ng serve
```

### Run with server-side rendering
```bash
npm run build:ssr
npm run serve:ssr
```

Then open:
```
http://localhost:4000
```

---

## 🧠 What This Project Demonstrates

- Component-based application design in Angular
- Clear separation of responsibilities between components
- Managing shared state using TypeScript models
- Angular routing and module organization
- Understanding of server-side rendering concepts

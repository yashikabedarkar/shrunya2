# 🪔 Shrunya – Culture & Heritage Platform

> A digital platform to **preserve, promote, and showcase India's cultural heritage**: temples, festivals, and regional traditions, organized state by state.

![Status](https://img.shields.io/badge/status-in%20development-orange)
![License](https://img.shields.io/badge/license-MIT-green)
![Made with](https://img.shields.io/badge/made%20with-React%20%7C%20Node.js%20%7C%20MySQL-blue)

---

## 📖 Table of Contents

1. [About the Project](#-about-the-project)
2. [Key Features](#-key-features)
3. [Tech Stack](#-tech-stack)
4. [System Architecture](#-system-architecture)
5. [Database Design](#-database-design)
6. [API Overview](#-api-overview)
7. [UI/UX Design](#-uiux-design)
8. [Project Structure](#-project-structure)
9. [Getting Started](#-getting-started)
10. [Environment Variables](#-environment-variables)
11. [Roadmap](#-roadmap)
12. [My Contributions](#-my-contributions)
13. [Contributing](#-contributing)
14. [License](#-license)

---

## 🌸 About the Project

India's cultural heritage is vast, but reliable information about it is scattered across blogs, books, and local knowledge. **Shrunya** brings it together in one interactive, searchable platform.

Users can explore detailed information about **temples, festivals, and regional traditions**, categorized by state, making it easier for students, travelers, researchers, and culture enthusiasts to discover and learn about India's living heritage.

**Goals**
- Preserve cultural knowledge in a structured digital form
- Make heritage information easy to discover and access
- Promote lesser-known destinations, art forms, and traditions
- Provide a clean, intuitive interface for all age groups

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🛕 **Temple Explorer** | Detailed pages with history, architecture, deities, location, timings, and visiting tips |
| 🎉 **Festival Guide** | Festival significance, rituals, regional variations, and seasonal timing |
| 🗺️ **State-wise Browsing** | Navigate all cultural content by Indian state/region |
| 🎨 **Traditions & Art Forms** | Traditional practices, dance, music, crafts, cuisine, and attire |
| 🔍 **Search & Filter** | Find content by name, state, category, or keyword |
| 🏛️ **Heritage Sites** | Historical places and cultural destinations with context |
| 🛠️ **Content Management** | Backend-managed content for adding and updating cultural entries |
| 📱 **Responsive Design** | Works across desktop, tablet, and mobile |

---

## 🧰 Tech Stack

> Update this section to match what you actually used.

| Layer | Technology |
|---|---|
| **Frontend** | React.js, HTML5, CSS3, JavaScript (ES6+) |
| **Backend** | Node.js, Express.js |
| **Database** | MySQL (relational design with normalized tables) |
| **Design** | Figma (wireframes, prototypes) |
| **Tools** | Git, GitHub, Postman, VS Code |

---

## 🏗️ System Architecture

```
┌────────────┐     HTTP/JSON     ┌──────────────────┐     SQL     ┌────────────┐
│  React UI  │ ────────────────▶ │ Express REST API │ ──────────▶ │   MySQL    │
│ (Frontend) │ ◀──────────────── │    (Backend)     │ ◀────────── │ (Database) │
└────────────┘                   └──────────────────┘             └────────────┘
```

- **Presentation layer:** React components, routing, and responsive UI
- **Application layer:** REST API with controllers, routes, and validation
- **Data layer:** Relational schema for states, temples, festivals, and traditions

---

## 🗄️ Database Design

### Entities

- **states**: Indian states/union territories
- **temples**: temple details linked to a state
- **festivals**: festival details linked to a state
- **traditions**: regional traditions, art forms, and practices linked to a state
- **heritage_sites**: historical and cultural destinations
- **media**: images associated with any content entry
- **categories**: classification of content types

### Relationships

```
states 1 ──── * temples
states 1 ──── * festivals
states 1 ──── * traditions
states 1 ──── * heritage_sites
temples / festivals / traditions / heritage_sites 1 ──── * media
```

### Sample Schema

```sql
CREATE TABLE states (
  state_id     INT PRIMARY KEY AUTO_INCREMENT,
  name         VARCHAR(100) NOT NULL UNIQUE,
  region       VARCHAR(50),
  description  TEXT
);

CREATE TABLE temples (
  temple_id     INT PRIMARY KEY AUTO_INCREMENT,
  state_id      INT NOT NULL,
  name          VARCHAR(150) NOT NULL,
  deity         VARCHAR(100),
  city          VARCHAR(100),
  history       TEXT,
  architecture  TEXT,
  timings       VARCHAR(100),
  image_url     VARCHAR(255),
  created_at    TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (state_id) REFERENCES states(state_id)
);

CREATE TABLE festivals (
  festival_id   INT PRIMARY KEY AUTO_INCREMENT,
  state_id      INT NOT NULL,
  name          VARCHAR(150) NOT NULL,
  significance  TEXT,
  rituals       TEXT,
  season_month  VARCHAR(50),
  image_url     VARCHAR(255),
  FOREIGN KEY (state_id) REFERENCES states(state_id)
);

CREATE TABLE traditions (
  tradition_id  INT PRIMARY KEY AUTO_INCREMENT,
  state_id      INT NOT NULL,
  title         VARCHAR(150) NOT NULL,
  type          ENUM('dance','music','craft','cuisine','attire','ritual','other'),
  description   TEXT,
  image_url     VARCHAR(255),
  FOREIGN KEY (state_id) REFERENCES states(state_id)
);
```

---

## 🔌 API Overview

Base URL: `/api/v1`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/states` | List all states |
| GET | `/states/:id` | State details with related content |
| GET | `/temples` | List temples (supports `?state=` and `?search=`) |
| GET | `/temples/:id` | Single temple details |
| GET | `/festivals` | List festivals (supports `?state=` and `?month=`) |
| GET | `/festivals/:id` | Single festival details |
| GET | `/traditions` | List traditions (supports `?state=` and `?type=`) |
| GET | `/traditions/:id` | Single tradition details |
| GET | `/search?q=` | Global search across all content |
| POST | `/temples` | Add a temple *(admin)* |
| PUT | `/temples/:id` | Update a temple *(admin)* |
| DELETE | `/temples/:id` | Remove a temple *(admin)* |

*(Same CRUD pattern applies to festivals, traditions, and heritage sites.)*

**Example response**

```json
{
  "temple_id": 12,
  "name": "Meenakshi Amman Temple",
  "state": "Tamil Nadu",
  "city": "Madurai",
  "deity": "Meenakshi",
  "timings": "5:00 AM – 12:30 PM, 4:00 PM – 9:30 PM"
}
```

---

## 🎨 UI/UX Design

- Wireframes and high-fidelity prototypes designed in **Figma**
- Culturally inspired visual identity: warm earthy tones and traditional motifs
- Card-based layouts for easy browsing, with a clear state → category → detail flow
- Mobile-first, responsive design with accessible typography and contrast

| Home | State Page | Temple Detail |
|---|---|---|
| ![Home](docs/screenshots/home.png) | ![State](docs/screenshots/state.png) | ![Temple](docs/screenshots/temple.png) |

> 📌 Add your screenshots to `docs/screenshots/`.

---

## 📁 Project Structure

```
shrunya/
├── client/                  # React frontend
│   ├── public/
│   └── src/
│       ├── components/      # Reusable UI components
│       ├── pages/           # Home, State, Temple, Festival, Tradition
│       ├── services/        # API calls
│       └── App.js
├── server/                  # Node.js backend
│   ├── config/              # DB connection
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   └── server.js
├── database/
│   ├── schema.sql           # Table definitions
│   └── seed.sql             # Sample data
├── docs/                    # Screenshots, ER diagram, design files
├── .env.example
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js v18+
- MySQL 8+
- npm or yarn

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/yashikabedarkar/shrunya.git
cd shrunya

# 2. Set up the database
mysql -u root -p < database/schema.sql
mysql -u root -p shrunya < database/seed.sql

# 3. Start the backend
cd server
npm install
cp ../.env.example .env     # then fill in your values
npm start

# 4. Start the frontend (new terminal)
cd client
npm install
npm start
```

Frontend: `http://localhost:3000`  
Backend API: `http://localhost:5000/api/v1`

---

## 🔐 Environment Variables

Create a `.env` file in `/server`:

```env
PORT=5000
DB_HOST=localhost
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=shrunya
```

---

## 🛣️ Roadmap

- [x] Database design and schema
- [x] UI/UX design and prototypes
- [x] Backend REST API
- [x] State-wise temple, festival, and tradition pages
- [ ] User authentication and admin dashboard
- [ ] Interactive India map for state selection
- [ ] Multilingual support (Hindi, Marathi, Tamil, and more)
- [ ] User contributions with moderation
- [ ] Bookmarks / favorites
- [ ] Virtual tours and audio guides
- [ ] Festival calendar with reminders

---

## 👩‍💻 My Contributions

- Designed the **relational database** schema and relationships for cultural content
- Created the **UI/UX** wireframes, prototypes, and visual design
- Developed the **backend** REST APIs and integrated them with the database
- Built features for exploring cultural destinations, heritage sites, and traditional practices through an interactive interface
- Improved content accessibility through search, filtering, and state-wise categorization

---

## 🤝 Contributing

Contributions are welcome, especially to expand cultural content.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.

---

<p align="center"><i>Preserving the past, inspiring the future. 🇮🇳</i></p>

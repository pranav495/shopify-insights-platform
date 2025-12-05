# Shopify Insights Platform

A multi-tenant Shopify Data Ingestion & Insights Service that provides real-time analytics and business intelligence for Shopify store owners.

## 🌟 Features

### Data Ingestion
- **Shopify OAuth Integration**: Secure connection to Shopify stores
- **Real-time Webhooks**: Instant updates for orders, customers, and products
- **Scheduled Syncing**: Automatic background data synchronization
- **Multi-tenant Architecture**: Support for multiple Shopify stores

### Analytics Dashboard
- **Revenue Trends**: Interactive charts showing revenue over time
- **Order Analytics**: Order volume, status distribution, and trends
- **Customer Insights**: Top customers, acquisition trends, lifetime value
- **Product Performance**: Best-selling products, inventory tracking
- **Abandoned Cart Recovery**: Track and analyze abandoned checkouts

### Security
- **Tenant Isolation**: Complete data separation between stores
- **JWT Authentication**: Secure API access
- **Role-based Access Control**: Admin and member roles

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend (Next.js)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   Dashboard │  │  Analytics  │  │   Settings  │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Backend API (Express.js)                     │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ Auth Routes │  │Analytics API│  │ Sync Service│             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
     ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
     │ PostgreSQL  │  │  Shopify    │  │  Webhooks   │
     │  Database   │  │    API      │  │   Handler   │
     └─────────────┘  └─────────────┘  └─────────────┘
```

## 🛠️ Tech Stack

### Backend
- **Node.js** with TypeScript
- **Express.js** for API framework
- **Prisma ORM** for database access
- **PostgreSQL** for data storage
- **node-cron** for scheduled tasks

### Frontend
- **Next.js 14** with App Router
- **React** with TypeScript
- **Tailwind CSS** for styling
- **Recharts** for data visualization
- **Axios** for API calls

## 📁 Project Structure

```
shopify-insights-platform/
├── backend/
│   ├── prisma/
│   │   ├── schema.prisma      # Database schema
│   │   └── seed.ts            # Demo data seeding
│   ├── src/
│   │   ├── config/            # Database config
│   │   ├── middleware/        # Auth, error handling
│   │   ├── routes/            # API endpoints
│   │   ├── services/          # Business logic
│   │   └── index.ts           # App entry point
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── app/               # Next.js pages
│   │   ├── components/        # React components
│   │   └── lib/               # Utilities, API client
│   └── package.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ 
- PostgreSQL 14+
- Shopify Partner Account (for API access)

---

### PostgreSQL Setup

#### 🐧 Linux (Ubuntu/Debian)

1. Install PostgreSQL:
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

2. Start PostgreSQL service:
```bash
sudo systemctl start postgresql
```

3. Create database and user:
```bash
sudo -u postgres psql
CREATE USER your_username WITH PASSWORD 'your_password';
CREATE DATABASE shopify_insights OWNER your_username;
GRANT ALL PRIVILEGES ON DATABASE shopify_insights TO your_username;
\q
```

> **Note:** To start PostgreSQL manually each time:
> ```bash
> sudo systemctl start postgresql
> ```
> To enable auto-start on boot:
> ```bash
> sudo systemctl enable postgresql
> ```

#### 🪟 Windows

1. Download PostgreSQL from [postgresql.org](https://www.postgresql.org/download/windows/)

2. Run the installer and remember the password you set for the `postgres` user

3. Open **pgAdmin** or **SQL Shell (psql)** from Start Menu

4. Create database and user (in psql):
```sql
CREATE USER your_username WITH PASSWORD 'your_password';
CREATE DATABASE shopify_insights OWNER your_username;
GRANT ALL PRIVILEGES ON DATABASE shopify_insights TO your_username;
```

> **Note:** PostgreSQL runs as a Windows service. To manage it:
> - Open **Services** (Win + R → `services.msc`)
> - Find **postgresql-x64-14** (or your version)
> - Right-click to Start/Stop/Set to Manual

#### 🍎 macOS

1. Install PostgreSQL using Homebrew:
```bash
brew install postgresql@14
```

2. Start PostgreSQL:
```bash
brew services start postgresql@14
```

3. Create database and user:
```bash
psql postgres
CREATE USER your_username WITH PASSWORD 'your_password';
CREATE DATABASE shopify_insights OWNER your_username;
GRANT ALL PRIVILEGES ON DATABASE shopify_insights TO your_username;
\q
```

---

### Backend Setup

1. Navigate to backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:

**Linux/macOS:**
```bash
cp .env.example .env
```

**Windows (Command Prompt):**
```cmd
copy .env.example .env
```

**Windows (PowerShell):**
```powershell
Copy-Item .env.example .env
```

Edit `.env` with your database URL and Shopify credentials.

4. Set up the database:
```bash
npx prisma generate
npx prisma migrate dev
```

5. (Optional) Seed demo data:
```bash
npm run seed
```

6. Start the development server:
```bash
npm run dev
```

The API will be available at `http://localhost:3001`

### Frontend Setup

1. Navigate to frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables:
```bash
echo "NEXT_PUBLIC_API_URL=http://localhost:3001" > .env.local
```

4. Start the development server:
```bash
npm run dev
```

The dashboard will be available at `http://localhost:3000`

## 🔑 Environment Variables

### Backend (.env)
```env
DATABASE_URL="postgresql://user:password@localhost:5432/shopify_insights"
JWT_SECRET="your-secure-jwt-secret"
SHOPIFY_API_KEY="your-shopify-api-key"
SHOPIFY_API_SECRET="your-shopify-api-secret"
SHOPIFY_APP_URL="http://localhost:3001"
FRONTEND_URL="http://localhost:3000"
PORT=3001
```

### Frontend (.env.local)
```env
NEXT_PUBLIC_API_URL=http://localhost:3001
```

## 📊 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `GET /api/auth/me` - Get current user

### Analytics
- `GET /api/analytics/summary` - Dashboard summary stats
- `GET /api/analytics/revenue-trend` - Revenue over time
- `GET /api/analytics/orders-by-date` - Orders by date
- `GET /api/analytics/top-customers` - Top spending customers
- `GET /api/analytics/top-products` - Best selling products
- `GET /api/analytics/order-status` - Order status distribution
- `GET /api/analytics/abandoned-carts` - Abandoned cart metrics

### Data Resources
- `GET /api/customers` - List customers
- `GET /api/orders` - List orders
- `GET /api/products` - List products

### Shopify Integration
- `GET /api/shopify/auth` - Initiate OAuth
- `GET /api/shopify/callback` - OAuth callback
- `POST /api/shopify/sync` - Trigger manual sync
- `GET /api/shopify/status` - Connection status

## 🎨 Dashboard Features

### Main Dashboard
- Real-time revenue and order metrics
- Interactive charts for trends
- Quick stats cards

### Customers Page
- Searchable customer list
- Customer details and order history
- Lifetime value tracking

### Orders Page
- Filterable order list
- Status-based filtering
- Order details view

### Products Page
- Product inventory overview
- Stock status indicators
- Sales performance

### Settings Page
- Shopify connection management
- Sync controls
- Sync history logs

## 🔄 Data Synchronization

The platform supports multiple sync modes:

1. **Full Sync**: Complete re-import of all data
2. **Incremental Sync**: Only fetch updated records
3. **Webhook Sync**: Real-time updates from Shopify
4. **Scheduled Sync**: Automatic background syncing

## 🚢 Deployment

### Using Docker

```bash
# Build and run with docker-compose
docker-compose up -d
```

### Manual Deployment

1. Build the frontend:
```bash
cd frontend && npm run build
```

2. Build the backend:
```bash
cd backend && npm run build
```

3. Deploy to your preferred hosting platform (Vercel, Railway, DigitalOcean, etc.)

## 📝 Demo Credentials

For testing with seeded data:
- **Email**: admin@demo.com
- **Password**: password123

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

MIT License - feel free to use this project for your own purposes.

## 🙋 Support

If you have any questions or issues, please open a GitHub issue or contact the maintainer.

---

Built with ❤️ for the Xeno Internship Assignment

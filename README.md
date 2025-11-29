# 🏙️ Khar Ka Mumbai - AI-Powered Fact Checker

<p align="center">
  <img src="https://img.shields.io/badge/node-%3E%3D18.0.0-green.svg" alt="Node">
  <img src="https://img.shields.io/badge/next.js-16.0.5-black.svg" alt="Next.js">
  <img src="https://img.shields.io/badge/python-3.9+-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/license-ISC-yellow.svg" alt="License">
</p>

**Real-time AI-powered fact-checking platform for Mumbai news, rumors, and misinformation.** Combat fake news affecting Mumbai's citizens by automatically verifying claims from social media, WhatsApp, and other sources using AI and community voting.

---

## 🌟 Features

| Feature | Description |
|---------|-------------|
| 🤖 **AI Verification** | Gemini-powered claim analysis and fact-checking |
| 🐦 **Twitter Integration** | Auto-ingest tweets about Mumbai for verification |
| 💬 **WhatsApp Bot** | Submit claims via WhatsApp using Twilio |
| 🗳️ **Community Voting** | Democratic verification through user votes |
| 🗺️ **Mumbai Map** | Interactive map showing claim locations |
| 🔍 **Claim Extraction** | NLP-based extraction of verifiable claims |
| 🖼️ **Image Analysis** | Deepfake detection and reverse image search |
| 📊 **Real-time Dashboard** | Live feed of claims with status updates |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Frontend (Next.js)                       │
│                    Vercel / localhost:3000                       │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Backend API (Express)                       │
│                    Render / localhost:4000                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐ │
│  │ Claims   │  │ Votes    │  │ WhatsApp │  │ Twitter Polling  │ │
│  │ Routes   │  │ Routes   │  │ Routes   │  │ Adapter          │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
         │                              │
         ▼                              ▼
┌─────────────────┐          ┌─────────────────────────────────────┐
│    Supabase     │          │       Python Microservices          │
│   (Database)    │          │  ┌───────────┐  ┌────────────────┐  │
│                 │          │  │  Claim    │  │   Deepfake     │  │
│  • claims       │          │  │ Extractor │  │   Detector     │  │
│  • votes        │          │  └───────────┘  └────────────────┘  │
│  • users        │          │  ┌───────────┐  ┌────────────────┐  │
└─────────────────┘          │  │  Image    │  │   Explain      │  │
                             │  │  Checker  │  │   Service      │  │
         │                   │  └───────────┘  └────────────────┘  │
         ▼                   │  ┌───────────────────────────────┐  │
┌─────────────────┐          │  │         Scrappers             │  │
│  Redis (Queue)  │          │  └───────────────────────────────┘  │
│   BullMQ Jobs   │          └─────────────────────────────────────┘
└─────────────────┘
```

---

## 📁 Project Structure

```
khar-ka-mumbai/
├── backend/                    # Node.js Express API
│   ├── adapters/              # External service adapters
│   │   └── twitterPolling.js  # Twitter API integration
│   ├── config/
│   │   └── supabaseClient.js  # Database configuration
│   ├── controllers/
│   │   ├── claim.controller.js
│   │   └── vote.controller.js
│   ├── middleware/
│   │   ├── errorHandler.js
│   │   ├── rateLimiter.js
│   │   └── validator.js
│   ├── models/
│   │   └── claim.js
│   ├── queue/
│   │   └── claimqueue.js      # BullMQ job queue
│   ├── routes/
│   │   ├── claimroutes.js
│   │   ├── voteRoutes.js
│   │   └── whatsappRoutes.js
│   ├── services/
│   │   ├── geminiClient.js    # Google Gemini AI
│   │   ├── geminiPrompts.js
│   │   ├── verificationServices.js
│   │   └── whatsappBot.js     # Twilio WhatsApp
│   ├── worker/
│   │   └── verificationworker.js
│   ├── app.js
│   └── index.js
│
├── frontend/                   # Next.js 16 React App
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── ClaimCard.tsx      # Individual claim display
│   │   ├── ClaimDetail.tsx    # Full claim view
│   │   ├── ClaimFeed.tsx      # Claims list
│   │   ├── ClaimForm.tsx      # Submit new claims
│   │   ├── CommunityVoting.tsx
│   │   ├── InteractiveMumbaiMap.tsx
│   │   ├── ShareModal.tsx
│   │   └── ui/                # Reusable UI components
│   └── lib/
│       ├── api.ts             # API client
│       └── utils.ts
│
├── services/                   # Python Microservices
│   ├── claim-extractor/       # NLP claim extraction
│   ├── deepfake-detector/     # AI deepfake detection
│   ├── explain/               # Explanation generation
│   ├── image-checker/         # Reverse image search
│   └── scrappers/             # Web scraping service
│
├── infra/
│   └── docker-compose.yaml
│
├── render.yaml                 # Render deployment config
└── README.md
```

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** v18+
- **Python** 3.9+
- **Redis** (for job queue)
- **Supabase** account (database)
- **Google Gemini** API key

### 1. Clone Repository

```bash
git clone https://github.com/pranayb1256/khara-kai-mumbai-hosted.git
cd khara-kai-mumbai-hosted
```

### 2. Backend Setup

```bash
cd backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env
```

Edit `.env` with your credentials:
```env
BACKEND_PORT=4000
NODE_ENV=development

# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key

# Google Gemini AI
GEMINI_API_KEY=your-gemini-api-key

# Redis (for BullMQ)
REDIS_URL=redis://localhost:6379

# Twitter (optional)
TWITTER_BEARER=your-twitter-bearer-token
TWITTER_POLL_QUERY=mumbai flood OR mumbai accident
TWITTER_POLL_INTERVAL=900

# Twilio WhatsApp (optional)
TWILIO_ACCOUNT_SID=your-account-sid
TWILIO_AUTH_TOKEN=your-auth-token
TWILIO_WHATSAPP_NUMBER=whatsapp:+14155238886

# CORS
CORS_ORIGIN=http://localhost:3000
```

Start the backend:
```bash
# Development mode
npm run dev

# Production mode
npm start

# Start verification worker (separate terminal)
npm run worker
```

✅ Backend runs on `http://localhost:4000`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Create environment file
echo "NEXT_PUBLIC_API_URL=http://localhost:4000/api/claims" > .env.local

# Start development server
npm run dev
```

✅ Frontend runs on `http://localhost:3000`

### 4. Python Services (Optional)

```bash
# Example: Claim Extractor
cd services/claim-extractor

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run service
uvicorn app:app --host 0.0.0.0 --port 8001
```

---

## 📡 API Endpoints

### Health Check
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Service health status |
| `GET` | `/` | API information |

### Claims
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/claims/ingest` | Submit new claim for verification |
| `GET` | `/api/claims` | List all claims (paginated) |
| `GET` | `/api/claims/:id` | Get specific claim details |
| `GET` | `/api/claims/search` | Search claims by keyword |

### Voting
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/claims/:id/votes` | Submit vote on a claim |
| `GET` | `/api/claims/:id/votes` | Get votes for a claim |

### WhatsApp
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/whatsapp/webhook` | Twilio webhook for incoming messages |

---

## 🗃️ Database Schema (Supabase)

### Claims Table
```sql
CREATE TABLE claims (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  text TEXT NOT NULL,
  source VARCHAR(50),           -- 'twitter', 'whatsapp', 'web'
  source_url TEXT,
  status VARCHAR(20) DEFAULT 'pending',  -- 'pending', 'verified', 'debunked', 'uncertain'
  confidence DECIMAL(3,2),
  priority INTEGER DEFAULT 5,
  location VARCHAR(100),
  category VARCHAR(50),
  evidence JSONB,
  explanation TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### Votes Table
```sql
CREATE TABLE votes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  claim_id UUID REFERENCES claims(id),
  user_id VARCHAR(100),
  vote VARCHAR(10),             -- 'true', 'false', 'uncertain'
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 🐳 Docker Deployment

### Using Docker Compose

```bash
cd infra

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

### Individual Service

```bash
# Build and run claim-extractor
cd services/claim-extractor
docker build -t claim-extractor .
docker run -p 8001:8000 claim-extractor
```

---

## ☁️ Production Deployment

### Deploy to Render (Backend)

1. Go to [render.com](https://render.com)
2. Connect your GitHub repository
3. Render will auto-detect `render.yaml`
4. Add environment variables in dashboard
5. Deploy!

### Deploy to Vercel (Frontend)

1. Go to [vercel.com](https://vercel.com)
2. Import `pranayb1256/khara-kai-mumbai-hosted`
3. Set root directory to `frontend`
4. Add environment variable:
   ```
   NEXT_PUBLIC_API_URL=https://your-backend.onrender.com/api/claims
   ```
5. Deploy!

---

## 🔧 Configuration

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `BACKEND_PORT` | No | API port (default: 4000) |
| `SUPABASE_URL` | Yes | Supabase project URL |
| `SUPABASE_ANON_KEY` | Yes | Supabase anonymous key |
| `GEMINI_API_KEY` | Yes | Google Gemini API key |
| `REDIS_URL` | No | Redis connection URL |
| `TWITTER_BEARER` | No | Twitter API bearer token |
| `TWILIO_ACCOUNT_SID` | No | Twilio account SID |
| `TWILIO_AUTH_TOKEN` | No | Twilio auth token |
| `CORS_ORIGIN` | No | Allowed CORS origins |

---

## 🧪 Testing

### Test Backend API

```bash
# Health check
curl http://localhost:4000/health

# Submit a claim
curl -X POST http://localhost:4000/api/claims/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Heavy flooding reported in Andheri subway",
    "source": "web"
  }'

# Get all claims
curl http://localhost:4000/api/claims

# Search claims
curl "http://localhost:4000/api/claims/search?q=flood"
```

---

## 🎯 Mumbai-Specific Features

### Supported Locations
The system recognizes 50+ Mumbai locations including:
- **Western Line**: Churchgate, Dadar, Bandra, Andheri, Borivali
- **Central Line**: CST, Kurla, Ghatkopar, Thane, Kalyan
- **Harbour Line**: Wadala, Chembur, Panvel
- **Areas**: Colaba, Powai, Worli, Lower Parel, BKC

### Crisis Categories
- 🌊 **Floods** - Waterlogging, rain damage
- 🚗 **Accidents** - Road/rail accidents
- 🔥 **Fire** - Building fires, explosions
- 🏥 **Health** - Disease outbreaks
- 🚦 **Traffic** - Road blocks, diversions
- 🏗️ **Infrastructure** - Bridge/building issues

### Official Source Detection
Automatically identifies claims referencing:
- BMC (Municipal Corporation)
- Mumbai Police
- Indian Railways
- BEST Bus Service
- MCGM, MHADA, MSRTC

---

## 🛡️ Security

- ✅ Helmet.js security headers
- ✅ CORS configuration
- ✅ Rate limiting (general + strict)
- ✅ Input validation middleware
- ✅ Error handling middleware
- ✅ Environment variable protection

---

## 📊 Tech Stack

### Backend
| Technology | Purpose |
|------------|---------|
| Node.js 18+ | Runtime |
| Express 5 | Web framework |
| Supabase | PostgreSQL database |
| BullMQ | Job queue |
| Redis | Queue storage |
| Gemini AI | Fact verification |
| Twilio | WhatsApp integration |
| Twitter API | Social media ingestion |

### Frontend
| Technology | Purpose |
|------------|---------|
| Next.js 16 | React framework |
| TypeScript | Type safety |
| Tailwind CSS 4 | Styling |
| Framer Motion | Animations |
| Lucide React | Icons |
| Axios | HTTP client |

### Python Services
| Technology | Purpose |
|------------|---------|
| FastAPI | API framework |
| Pydantic | Data validation |
| TensorFlow | Deepfake detection |
| BeautifulSoup | Web scraping |

---

## 🛣️ Roadmap

- [x] Core API with claim ingestion
- [x] Gemini AI integration
- [x] Twitter polling adapter
- [x] WhatsApp bot integration
- [x] Community voting system
- [x] Interactive Mumbai map
- [ ] Mobile app (React Native)
- [ ] Multi-language support (Hindi, Marathi)
- [ ] Browser extension
- [ ] Telegram bot
- [ ] Advanced ML models

---

## 🤝 Contributing

1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

---

## 📄 License

This project is licensed under the ISC License.

---

## 👥 Team

**Khar Ka Mumbai Team** - Building trust in Mumbai's information ecosystem.

---

<p align="center">
  <b>Khar Ka Mumbai</b> 🏙️
  <br>
  <i>Fighting misinformation, one claim at a time.</i>
</p>

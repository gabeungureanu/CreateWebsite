# CLAUDE.md - AI Assistant Guide for JubileeVerse Website Generator

## Project Overview

**JubileeVerse Website Generator** is an AI-powered web application that creates complete, content-rich websites. It generates:
- 12 AI-generated writers with unique personas
- 3, 7, or 12 categories
- 12 articles per category (36-144 total)
- SEO optimization and internal linking
- Export options (Static HTML, WordPress, Ghost)

## Technology Stack

- **Backend**: Node.js with Express (ES modules)
- **Frontend**: Vanilla HTML/CSS/JavaScript
- **AI Integration**: OpenAI GPT-4o + Anthropic Claude Sonnet 4
- **Data Storage**: File-based JSON in `.webstore/` directory
- **Port**: 3001 (default)

## Project Structure

```
CreateWebsite/
├── CLAUDE.md               # AI assistant guidelines (this file)
├── package.json            # Node.js dependencies
├── server.js               # Main Express server with all API routes
├── create_website.html     # Website creation wizard frontend
├── .env                    # API keys (DO NOT COMMIT)
├── .env.example            # Template for environment variables
└── .webstore/              # Generated data storage
    ├── .registry/
    │   └── sites_history.json    # Registry of all generated sites
    └── sites/
        └── [SITECODE]-[domain]/  # Individual site folders
            ├── [SITECODE].config.json
            ├── writers/          # Writer personas
            ├── categories/       # Category definitions
            ├── articles/         # Generated articles
            ├── sitemap/          # XML/HTML sitemaps
            ├── theme/            # Theme configuration
            └── export/           # Final export files
```

## 7-Step Website Generation Workflow

| Step | Title | Description |
|------|-------|-------------|
| 1 | Create Website | Enter domain name, overview, select categories (3/7/12), Quick Mode toggle |
| 2 | Generate Writers | AI determines FB/BB content type, displays 13 Inspire Family personas (FB) or generates 12 business writers (BB) |
| 3 | Generate Categories | AI creates category structure based on niche |
| 4 | Generate Articles | Creates 12 articles per category with photos |
| 5 | Generate Sitemap | Creates XML sitemap, HTML sitemap, RSS feeds |
| 6 | Configure Theme | Style and branding configuration |
| 7 | Export Website | Output to HTML, WordPress, or Ghost format |

## Content Type Detection

The system automatically detects website type:

**Faith-Based (FB) Indicators:**
- Keywords: Christian, biblical, ministry, prayer, worship, faith, church, spiritual, gospel, Jesus, God, theology, devotional, discipleship

**Business-Based (BB) Indicators:**
- Keywords: business, corporate, enterprise, B2B, SaaS, technology, marketing, sales, ROI, productivity, management, strategy, startup

## Writer Personas

### Faith-Based Sites (13 Inspire Family Personas)
Pre-defined personas including:
- Sarah Chen (Youth Ministry)
- Rev. Marcus Thompson (Biblical Scholar)
- Emily Rodriguez (Family Counselor)
- Dr. James Peterson (Old Testament Professor)
- Lisa Anderson (Worship Leader)
- Pastor David Martinez (Church Planter)
- Rachel Kim (Prayer Ministry)
- Michael Brooks (Men's Ministry)
- Grace Williams (Women's Ministry)
- Dr. Nathan Cooper (Christian Apologist)
- Jennifer Park (Children's Ministry)
- Thomas Reed (Senior Pastor)
- Sophia Martinez (Spiritual Formation)

### Business-Based Sites
AI generates 12 unique writers (6 male, 6 female) customized to the niche/industry.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | Health check with API key status |
| GET | `/api/websites` | List all generated websites |
| GET | `/api/website/:siteCode` | Get specific site details |
| POST | `/api/website/analyze-domain` | Step 1: Analyze domain only |
| POST | `/api/website/analyze-and-generate-writers` | Step 1+2: Analyze and generate writers |

## Environment Variables

```env
# Required - At least one AI provider
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-proj-...

# Optional - Backup key for quota failover
OPENAI_API_KEY_BACKUP=sk-proj-...

# Optional - Custom storage path
WEBSTORE_PATH=/path/to/.webstore

# Optional - Custom port (default: 3001)
PORT=3001
```

## Development Commands

```bash
# Install dependencies
npm install

# Start server (development)
npm start

# Start with auto-reload (if nodemon installed)
npm run dev
```

## Key Conventions for AI Assistants

### Code Style

1. **ES Modules**: Use `import/export` syntax, not CommonJS
2. **Async/Await**: Prefer async/await over callbacks
3. **Error Handling**: Always wrap API calls in try/catch
4. **Logging**: Use console.log with emoji prefixes for visual clarity:
   - `🌐` for domain operations
   - `🤖` for AI calls
   - `✅` for success
   - `❌` for errors
   - `⚠️` for warnings
   - `📋` for listings
   - `🔑` for API key operations

### Frontend Styling

1. **Color Scheme** (CSS variables):
   - `--gold: #d4af37` - Primary accent
   - `--yellow: #fbbf24` - Highlights
   - `--navy: #1a1a2e` - Background
   - `--black: #000000` - Header
   - `--white: #f8f8f8` - Text

2. **Fonts**:
   - Headers: `'Cinzel', serif` (elegant, formal)
   - Body: `'Inter', sans-serif` (clean, readable)

3. **UI Components**:
   - Animated status dot with wave animations
   - Gold borders on inputs/panels
   - Custom checkboxes with gold/black styling
   - Right-aligned action buttons

### API Key Management

The server implements automatic failover:
1. Primary OpenAI key is tried first
2. If quota exceeded, automatically switches to backup key
3. Logs which key is being used
4. Both Anthropic and OpenAI are supported

### Data Persistence

- All data stored in `.webstore/` directory
- Site codes format: `WEB-[DOMAIN]-[TIMESTAMP]`
- JSON files for configuration and registries
- No external database required

## Important Notes

### DO NOT:
- Commit `.env` file with API keys
- Use all caps for branding (use `JubileeVerse.com` not `JUBILEEVERSE.COM`)
- Make overview field required (it's optional)
- Assume API keys are configured - always check first

### ALWAYS:
- Use backup API key when primary hits quota
- Show loading states during AI operations
- Validate domain name is provided before proceeding
- Save category selection to cookie for persistence
- Use Cinzel font for logo and titles consistently

## File Naming Conventions

- HTML pages: `create_[feature].html`
- Config files: `[SITECODE].config.json`
- Writer data: `web_writers.json`
- Category data: `web_categories.json`
- Article data: `web_articles.json`

## Testing

1. Start server: `npm start`
2. Open browser: `http://localhost:3001`
3. Test Faith-Based: Enter domain like `faithfulparenting.com` with Christian-related overview
4. Test Business: Enter domain like `techstartupblog.com` with business overview
5. Verify writers table displays correct persona set

## Troubleshooting

| Issue | Solution |
|-------|----------|
| API quota exceeded | Add `OPENAI_API_KEY_BACKUP` to `.env` |
| Button not working | Clear browser cache (Ctrl+Shift+R) |
| Font not displaying | Check Google Fonts link is loading |
| Writers not generating | Check console for API errors |
| Server won't start | Verify Node.js 18+ installed |

---

*Last updated: December 2024*
*Based on JubileeVerse Website Generator v1.0*

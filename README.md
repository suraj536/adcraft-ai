# AdCraft AI 🚀

\<p align="center">   \<img width="1920" height="848" alt="AdCraft AI" src="[https://github.com/user-attachments/assets/70feb092-4224-4896-9a5e-c41811c1395a](https://github.com/user-attachments/assets/70feb092-4224-4896-9a5e-c41811c1395a)" /> \</p>

\<p align="center">   \*\*AI-Powered Advertising Creative Studio\*\* \</p>

\<p align="center">   \<a href="[https://adcraft-ai-neon.vercel.app/](https://adcraft-ai-neon.vercel.app/)">Live Demo\</a> ·   \<a href="[https://github.com/suraj536/adcraft-ai](https://github.com/suraj536/adcraft-ai)">GitHub Repository\</a> \</p>

AdCraft AI is an AI-powered advertising creative platform designed to help marketers, businesses, and content creators generate professional advertising copy and creative assets. It combines a chat-based experience with a dedicated Creative Studio, multiple AI providers, and workspace-based project organization.

The platform supports AI-assisted copy generation, creative variations, and visual generation through configurable AI providers.

---

## ✨ Features

- 🤖 **AI Text Ad Generation** — Generate advertising copy for Google Ads, Facebook Ads, Instagram, and other marketing platforms.
- 🎨 **AI Image Generation** — Generate advertising visuals using supported image-generation providers.
- 🔄 **Multi-Provider AI Integration** — Cloudflare Workers AI as the primary text-generation provider, with Google Gemini as a backup.
- 🧠 **Deterministic Fallback** — Provides a template-based fallback when AI generation is unavailable.
- 🖼️ **Multiple Visual Models** — Supports Cloudflare FLUX models and selectable Stability AI generation.
- ✍️ **Creative Variations** — Generate and refine multiple advertising copy variations.
- 💬 **Chat-Based Workflow** — Interact with AI to develop and refine advertising content.
- 📁 **Workspace Management** — Organize projects and conversations in separate workspaces.
- 📝 **Prompt Management** — Save and reuse advertising prompts.
- 🔐 **Authentication and Data Security** — Supabase-based authentication and database integration.
- ⚙️ **Quota Management** — Server-side usage controls and provider-budget tracking for supported AI operations.
- ☁️ **Cloud Deployment** — Deployed using Vercel.

---

## 🛠️ Technology Stack

| Layer            | Technologies                                 |
| ---------------- | -------------------------------------------- |
| Frontend         | Next.js 14, React 18, TypeScript             |
| UI and Styling   | Tailwind CSS, Radix UI                       |
| Backend          | Next.js API Routes                           |
| Database         | Supabase PostgreSQL                          |
| Authentication   | Supabase Auth                                |
| Primary Text AI  | Cloudflare Workers AI                        |
| Backup Text AI   | Google Gemini                                |
| Visual AI        | Cloudflare FLUX, Stability AI                |
| Usage Management | Supabase-backed quota and reservation system |
| Deployment       | Vercel                                       |
| Testing          | Jest, TypeScript, Playwright                 |

---

## 🧠 AI Provider Architecture

AdCraft AI uses a provider-based architecture to support different AI services.

### Text Generation

1. **Primary:** Cloudflare Workers AI
2. **Backup:** Google Gemini
3. **Fallback:** Deterministic template-based generation

### Image Generation

- Cloudflare FLUX — Default visual-generation provider.
- Stability AI — Additional selectable image-generation provider.

Provider availability depends on API credentials, configuration, and provider quotas.

---

## 🚀 Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/suraj536/adcraft-ai.git
cd adcraft-ai
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root.

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_or_publishable_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

# Cloudflare Workers AI
CLOUDFLARE_ACCOUNT_ID=your_cloudflare_account_id
CLOUDFLARE_API_TOKEN=your_cloudflare_api_token

# Google Gemini
GOOGLE_GEMINI_API_KEY=your_google_gemini_api_key

# Stability AI
STABILITY_API_KEY=your_stability_api_key
```

**Security notes:**

- Never commit `.env.local` or expose API credentials in frontend code.
- `SUPABASE_SERVICE_ROLE_KEY` must remain server-side. Never prefix it with `NEXT_PUBLIC_`.
- Use the appropriate environment variables in your Vercel project settings for production deployment.
- Keep production credentials out of Preview environments unless explicitly required.

For automated Supabase Storage cleanup configuration, refer to [supabase/README.md](supabase/README.md).

### 4. Run the development server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

---

## ☁️ Deployment on Vercel

AdCraft AI is deployed on Vercel.

**Live application:**
[https://adcraft-ai-neon.vercel.app/](https://adcraft-ai-neon.vercel.app/)

To deploy your own instance:

1. Push the project to your GitHub repository.
2. Open [Vercel](https://vercel.com).
3. Import the GitHub repository.
4. Configure the required production environment variables.
5. Verify the Next.js build settings.
6. Deploy the application.
7. Test authentication, workspace access, and AI-generation functionality.

**Important:** Quota-backed AI operations also require the corresponding AdCraft database migration to be applied to the target Supabase project. Configure the required server-side credentials before enabling those operations.

---

## 🔑 Required API Services

| Service       | Purpose                                   | Developer Portal                                           |
| ------------- | ----------------------------------------- | ---------------------------------------------------------- |
| Cloudflare    | Primary text AI and FLUX image generation | [Cloudflare Dashboard](https://dash.cloudflare.com/)       |
| Google Gemini | Backup text-generation provider           | [Google AI Studio](https://aistudio.google.com/apikey)     |
| Stability AI  | Additional image-generation provider      | [Stability AI](https://platform.stability.ai/account/keys) |
| Supabase      | Authentication and PostgreSQL database    | [Supabase](https://supabase.com/)                          |
| Vercel        | Application deployment                    | [Vercel](https://vercel.com/)                              |

API access, billing, and usage limits depend on the provider's current account plan.

---

## 💡 How to Use

1. **Sign up or log in** to access the application.
2. **Create or select a workspace** for your advertising project.
3. **Open the Creative Studio** to start creating advertising content.
4. **Describe your advertising requirements**, including product, target audience, platform, and tone.
5. **Generate advertising copy** using the configured AI provider.
6. **Explore creative variations** and refine the results.
7. **Generate visual assets** using an available image-generation provider.
8. **Save and organize** your advertising work.

### Example Prompt

```text
Write 3 Google Ads headlines for a fitness app
targeting busy professionals aged 25–40.

Tone: Motivational.
Character limit: 30 characters per headline.

Also suggest 2 advertising descriptions.
```

---

## 🔐 Security and Usage Management

AdCraft AI incorporates server-side security and usage-management controls, including:

- Supabase authentication and server-side authorization checks.
- Protection of sensitive provider credentials.
- Server-side validation of supported AI operations.
- SSRF protections for supported outbound API and OpenAPI execution paths.
- User quota reservations and usage tracking.
- Provider-budget accounting for supported AI requests.
- Database-backed access controls for quota-management operations.

Some AI operations depend on the required Supabase database migration and server-side environment configuration.

---

## 🧪 Development and Testing

Run the available project checks:

```bash
# TypeScript validation
npx tsc --noEmit

# Lint
npm run lint

# Jest test suite
npm test -- --runInBand

# Production build
npm run build
```

---

## 📂 Project Structure

```text
adcraft-ai/
├── app/
│   ├── api/              # Backend API routes
│   └── [locale]/         # Application pages and workspaces
├── components/           # Reusable UI components
├── lib/                  # Shared application logic
│   └── server/           # Server-side utilities
├── supabase/
│   └── migrations/       # Database migrations
├── __tests__/            # Automated tests
├── public/               # Static assets
├── package.json
└── README.md
```

---

## 🤝 Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run the relevant project checks.
5. Submit a pull request with a clear description.

---

## 📄 License

Refer to the repository's license file for licensing and usage terms.

---

## 👨‍💻 Project

**AdCraft AI — AI-Powered Advertising Creative Studio**

- **GitHub:** [https://github.com/suraj536/adcraft-ai](https://github.com/suraj536/adcraft-ai)
- **Live Demo:** [https://adcraft-ai-neon.vercel.app/](https://adcraft-ai-neon.vercel.app/)

Built with Next.js, Supabase, Cloudflare Workers AI, Google Gemini, and Stability AI.

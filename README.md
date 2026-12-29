# BizMate

**BizMate** is a single, unified business operations web application built for small and mid-sized retail and wholesale businesses in Bangladesh (in BDT `৳`). It solves all five critical business problems from the **Hackathon Week 1: Question and Rulebook** inside one connected dashboard.

- **Live Demo:** https://untitled-966396241952.asia-south1.run.app
- **GitHub Repository:** https://github.com/sabihaesha847-rgb/BizMate

---

## 1. Who faces each of the five problems, and why is it critical?

| # | Problem | Who faces it | Why it is critical |
|---|---------|-------------|-------------------|
| 1 | **Cash flow: customers pay late** | Retail & wholesale shop owners, B2B suppliers, and small distributors who sell on credit or accept partial payments (bKash, Nagad, Bank Transfer). | Unpaid and overdue invoices lock up working capital. Without knowing who owes money and what is overdue, businesses struggle to pay suppliers, rent, or salaries even when sales look strong. |
| 2 | **Inventory: stock runs out** | Store managers, online sellers, and wholesalers managing dozens or hundreds of SKUs across multiple categories. | Stockouts on fast-moving items cause lost sales and push buyers to competitors. Manual tracking often detects low stock too late—after shelves are already empty. |
| 3 | **Pricing: sales do not cover costs** | Small founders, resellers, and gadget/retail traders setting selling prices informally without accounting for fixed overhead. | If selling prices only beat the product's purchase cost and ignore rent, packaging, courier, and marketing (fixed costs), higher sales volume can still result in a net loss. |
| 4 | **Sales: leads are forgotten** | Small business owners and sales teams receiving inquiries across Facebook Ads, WhatsApp, phone referrals, and walk-ins. | Without a central pipeline and follow-up dates, hot inquiries slip through the cracks, wasting ad spend and handing ready buyers to faster competitors. |
| 5 | **Customers: complaints are missed** | Customer support staff and owners juggling delivery delays, damaged boxes, payment mismatches, and warranty questions. | Slow or inconsistent replies turn minor courier or packaging mistakes into negative reviews, refund disputes, and permanent customer churn. |

---

## 2. How does BizMate solve each problem?

All five modules live in one connected application sharing realistic Bangladeshi business data in **BDT (`৳`)**, with live summary cards on the main **Dashboard** and alert indicators in the **Notification Center**:

1. **Finance & Invoices (`/finance`)**
   - Tracks all invoices with customer name, phone, issued date, due date, total amount, amount paid, payment method, and status (`Paid`, `Pending`, `Overdue`).
   - Automatically highlights overdue invoices and calculates **total outstanding balance**, **overdue amount**, and **collected revenue**.
   - Supports creating new invoices, recording **partial or full payments**, marking invoices paid, filtering/searching, and **CSV export**.

2. **Inventory Management (`/inventory`)**
   - Tracks every product SKU with category, supplier, unit cost, current stock quantity, minimum reorder level, and studio product thumbnail.
   - Automatically flags **Low Stock** and **Out of Stock** items with clear reorder warnings and suggested restock quantities.
   - Supports adding new products, **uploading/previewing/replacing/removing product photos**, quick restocking, and linking any SKU directly into the Pricing Calculator (`/pricing?sku=...`).

3. **Pricing & Profitability Calculator (`/pricing`)**
   - Takes fixed costs, variable cost per unit, target margin percentage, and expected sales volume.
   - Instantly computes **recommended selling price**, **break-even quantity**, **unit contribution**, and **projected net profit**, accompanied by an interactive **break-even Recharts visualization**.
   - Allows **loading unit cost directly from Inventory**, and saving/comparing/deleting pricing scenarios.

4. **Sales & Leads Pipeline (`/sales`)**
   - Records leads with contact details, acquisition source (`Facebook Ads`, `WhatsApp`, `Referral`, `Direct`, `Website`), estimated deal value, stage (`New`, `Interested`, `Negotiation`, `Converted`), follow-up date, and notes.
   - Highlights **overdue and due-today follow-ups** so no customer inquiry is forgotten.
   - Allows inline stage updates and **one-click conversion**: a `Converted` lead displays a **Create Invoice** button that jumps straight to Finance (`/finance`) with the customer and deal amount pre-filled.

5. **Customer Support & Complaints (`/support`)**
   - Logs, searches, and filters customer complaints by keyword, priority (`Urgent`, `Medium`, `Low`), category, and status (`Open`, `In Progress`, `Resolved`).
   - Includes a **Ticket Review & Summary** panel (sentiment, urgency level, summary, recommended action, suggested category) powered by a secure server-side endpoint (`/api/analyze-complaint`).
   - Includes a **Response Composer** (`/api/generate-reply`) that helps draft polite, ready-to-send replies in `Empathetic`, `Concise`, or `Formal` tones, plus one-click copy and ticket resolution.

---

## 3. Which stack and AI models or tools did you use, and for what?

### Tech Stack
- **Frontend:** React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router DOM v7
- **UI & Data Libraries:** Lucide React (icons), Recharts (revenue, sales, and break-even charts), TanStack Table v8 (`8.21.3` for sortable/filterable/paginated tables), React Hook Form + Zod (form handling and validation), `date-fns` (date formatting/calculations)
- **Backend Server:** Node.js + Express (`server.ts`) hosting `/api/*` endpoints securely so API keys are never exposed in client code
- **Cloud Database, Auth & Storage:** Supabase (`@supabase/supabase-js`)
  - **Authentication:** Email/password sign-up and sign-in
  - **PostgreSQL Database (`supabase/schema.sql`):** 9 tables (`profiles`, `businesses`, `invoices`, `products`, `saved_pricings`, `leads`, `complaints`, `activities`, `notifications`) protected by **Row Level Security (RLS)** scoped to `auth.uid()`
  - **Storage:** `bizmate-documents` bucket for uploaded product images
  - **Offline / Fallback Mode:** Automatically falls back to `localStorage` when Supabase environment variables are not set, keeping the app runnable locally without cloud credentials

### AI Tools & Models Used (Rule 3 Disclosure)
- **Google AI Studio (Gemini):**
  - Assisted in building and structuring the modular React + TypeScript frontend, responsive layout, forms, validation schemas, and charts.
  - Wired Supabase Auth, PostgreSQL CRUD with RLS, and Storage image upload with safe environment-variable validation.
  - Helped debug build/type issues (e.g., pinning `@tanstack/react-table` to `8.21.3`, Tailwind custom theme tokens, and safe Supabase URL validation).
  - Assisted in writing and organizing documentation (`README.md`).
- **Gemini API (`@google/genai`, server-side only):**
  - Powers `/api/analyze-complaint` (structured ticket review: sentiment, urgency, summary, recommended action, suggested category) and `/api/generate-reply` (drafting customer responses in chosen tone) inside the **Customer Support** module.
- **Image Generation (AI Studio):**
  - Generated consistent, clean studio product thumbnails for the sample Inventory catalog.

> All secret keys (`GEMINI_API_KEY`) stay strictly on the server via environment variables, and only public client keys (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`) are read by the browser. A runtime safety guard explicitly blocks `sb_secret_` keys from ever initializing in frontend code.

---

## 4. How is the website run and tested? (One example per problem)

### Option A: Live Demo (Fastest)
Open the live link: **https://untitled-966396241952.asia-south1.run.app**

Click **Launch App / Sign in** using the built-in sample workspace (or register a new account). No passwords or personal keys are stored in this README.

### Option B: Run Locally
```bash
# 1. Install dependencies
npm install

# 2. (Optional) Copy .env.example to .env and configure your own keys
#    - GEMINI_API_KEY (for server-side complaint analysis & reply drafting)
#    - VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY (optional; uses localStorage if unset)

# 3. Start development server (Express + Vite on http://localhost:3000)
npm run dev

# 4. Type-check and build for production
npm run lint
npm run build
## 5. Limitations

- AI-generated customer replies may require human review before sending.
- AI features depend on API availability and usage limits.
- Local demo mode does not provide the same reliability as a production database.
- Business calculations depend on accurate user-provided information.
- Advanced payment gateway and external accounting integrations are not currently available.

## 6. Future Improvements

- Integration with local payment services such as bKash and Nagad.
- Automated invoice reminders through SMS and email.
- Advanced inventory demand forecasting.
- More detailed business analytics and reporting.
- Multi-user roles and permission management.
- Mobile application support.
- Improved AI-powered sales and customer insights.

## 7. Security and Data Privacy

- Sensitive API keys are stored in environment variables.
- Supabase Row Level Security (RLS) should protect user-specific data.
- No real customer passwords or personal information should be included in demo data.
- AI-generated customer replies should be reviewed before sending.

## 8. Conclusion

BizMate brings five essential business management solutions together in one platform: Finance, Inventory, Pricing, Sales, and Customer Support.

It aims to help small and medium-sized businesses in Bangladesh manage daily operations, reduce common business challenges, and make better decisions through a unified and user-friendly system.

**One Platform. Five Critical Business Problems. Smarter Business Management.**

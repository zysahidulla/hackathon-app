# Seller Shield

**AI-assisted order screening and dispute support for small online sellers, built on the PayPal sandbox.**

Seller Shield was built for the PayPal AI Hackathon on Devpost. It helps a small seller review orders before capturing payment and prepare a response when a buyer opens a dispute. The AI makes recommendations only; the seller makes the decisions.

> Seller Shield is an independent hackathon project. It is not made by or affiliated with PayPal. It runs only against the PayPal **sandbox** (test money, test accounts).

**Team:** Zamanttha Zyrah Sahidulla and Marc Jairo Lim

---

## The problem

Small sellers do not have a fraud team. They have to guess which orders are risky, and when a buyer opens a dispute they have to gather order details, tracking, and messages by hand under a deadline. Both are slow, stressful, and easy to get wrong.

## What it does

### 1. Order screening

- The seller enters an amount and item, and the app creates a PayPal sandbox order.
- The buyer opens the checkout link and approves the payment with a sandbox Personal account. Seller Shield then reads the buyer and shipping details from PayPal and scores the order from 0 to 100.
- The dashboard displays a risk meter, the rules that fired, and a Gemini-generated explanation and recommendation: **approve**, **review**, or **hold**.
- The seller can approve or hold the order. Approval attempts to capture payment through PayPal; the app can retry capture if needed.
- The baseline is four simulated sample orders. Only those and orders the seller approves are used as trusted history for later scoring.

### 2. Dispute evidence builder

The **Disputes** page loads disputes from the PayPal sandbox and matches them to Seller Shield orders when possible. For an actionable dispute, the seller can build an evidence packet with a summary, key facts, timeline, and editable draft reply. Gemini drafts the summary and reply; the seller reviews and edits them before submitting. Depending on the dispute stage, the app sends a message to the buyer or submits requested fulfillment evidence through PayPal.

**Demo warning:** the sandbox does not provide shipping or chat history. Seller Shield generates simulated tracking events and messages for the evidence packet. Do not treat simulated tracking or chat as real evidence.

---

## What is real and what is simulated

The PayPal sandbox does not provide real buyer locations, order history, shipping tracking, or buyer-seller chat. We are upfront about what that means:

| Part | Status |
|---|---|
| PayPal authentication, order creation, buyer approval, payment capture, and dispute records | **Real PayPal sandbox API calls** (test accounts and test money) |
| Buyer and shipping countries on paid orders | **Read from the sandbox buyer/order** |
| AI explanations, recommendations, summaries, and draft replies | **Google Gemini API** (rule-based fallback if unavailable) |
| Seller's initial order history | **Simulated** (4 sample orders in `server.js`) |
| Shipping tracking and buyer-seller chat used in dispute packets | **Simulated** (`data/mockContext.js`) |
| Distance between countries | **Approximate** (country-center coordinates, not actual addresses) |

Orders are saved locally in `data/orders.json` and loaded when the server starts. The file is ignored by Git. The four sample history orders are recreated on startup.

---

## Risk rules

Each new order is compared against the seller's trusted history (seed orders plus approved orders). Points are added, then capped at 100.

| Rule | Points |
|---|---|
| Buyer country has never been seen in trusted history | +40 |
| New buyer country is more than 3,000 km from the closest trusted country | +15 |
| Amount is more than 3x the typical (median) trusted order | +30 |
| New buyer country combined with a large order | +10 |
| Buyer country differs from ship-to country | +20 |
| Three or more orders in the last 10 minutes | +20 |

**Levels:** 0 to 29 is low, 30 to 59 is medium, 60 and above is high.

The scoring is rule-based on purpose. The rules decide the score, so it is predictable and explainable, and the AI explains it and recommends an action. The rules are simple heuristics for a prototype, not a trained fraud model.

## How the AI is used

- **Model:** Google Gemini, configured with the `GEMINI_MODEL` environment variable (default `gemini-3.1-flash-lite`).
- **Order screening input:** order amount, buyer and shipping countries, and the score and triggered rules.
- **Dispute drafting input:** dispute details and buyer message, plus linked order details and the simulated shipping and chat context when available.
- **Output:** an order explanation and recommendation, or a dispute summary and draft reply.
- **Safeguards:** prompts direct Gemini to use only provided facts and not to characterize a country or nationality as suspicious. The AI cannot approve, hold, capture, or submit a response. If an AI call fails, the app uses a rule-based fallback and labels it.

---

## Tech stack

- Node.js and Express (backend)
- Plain HTML, CSS, and JavaScript (frontend, no build step)
- PayPal REST APIs in the sandbox: OAuth2, Orders v2, and Disputes API
- Google Gemini API (generateContent)

## Project structure

```
server.js              Express server, PayPal API calls, scoring, and routes
ai.js                  Gemini order explanations and recommendations
evidence.js            Dispute evidence packet and Gemini draft generation
data/mockContext.js    Simulated shipping and chat for dispute demos
data/orders.json       Locally saved orders (created at runtime; Git-ignored)
public/index.html      Orders dashboard
public/disputes.html   Dispute dashboard
public/styles.css      Shared styles
.env.example           Environment variable template
```

---

## Run it locally

**Requirements:** Node.js 18 or newer and PayPal sandbox credentials. A Gemini API key enables AI-generated text; without it, the app uses its rule-based fallback.

### 1. Get the code and install

```bash
git clone https://github.com/zysahidulla/hackathon-app.git
cd hackathon-app
npm install
```

### 2. Get your keys

**PayPal sandbox credentials**
1. Log in to the [PayPal Developer Dashboard](https://developer.paypal.com/dashboard) and switch to **Sandbox**.
2. Go to **Apps & Credentials**, create an app (type **Merchant**), and copy the **Client ID** and **Secret**.
3. Under **Testing Tools, Sandbox Accounts**, find your sandbox **Personal** (buyer) account. Open its **View/Edit Account** menu to see the email and password. You will use it to approve payments.
4. On your sandbox **Business** account, make sure **Negative Testing** is off, and turn off **Payment Review** if it is on (it can hold captured payments as pending).

**Gemini API key**
1. Create a key in [Google AI Studio](https://aistudio.google.com).
2. If the default model name is rejected for your account, list the models available to your key and set `GEMINI_MODEL` to one that works.

### 3. Configure the environment

Copy `.env.example` to `.env` and add your PayPal sandbox credentials. Add a Gemini key if you want AI-generated explanations and drafts.

```powershell
# Windows PowerShell
Copy-Item .env.example .env
```

`.env`:

```
PAYPAL_CLIENT_ID=your_sandbox_client_id
PAYPAL_CLIENT_SECRET=your_sandbox_secret
GEMINI_API_KEY=your_gemini_key
GEMINI_MODEL=gemini-3.1-flash-lite
```

`GEMINI_API_KEY` and `GEMINI_MODEL` are optional; `GEMINI_MODEL` defaults to `gemini-3.1-flash-lite`. `.env` is listed in `.gitignore`. Never commit credentials.

### 4. Start the server

```bash
node server.js
```

Open **http://localhost:3000**.

---

## Try it

1. On the **Orders** page, use **Typical order** or **Large order** to fill the form, then click **Create PayPal order**.
2. Click **Open buyer checkout** and pay with a sandbox Personal account. The buyer and shipping countries come from that account/order, not from the form.
3. Return to Seller Shield. The order is scored and appears under **Needs your decision**. Review the risk score, triggered rules, and recommendation.
4. Choose **Approve order** or **Hold order**. Approval attempts payment capture. If it has not captured, follow the message shown on the dashboard; for a buyer-approval issue, approve the payment on PayPal and then use **Retry capture**.
5. To try disputes, open a dispute on a captured sandbox payment using the sandbox buyer account, then open **Disputes** and click **Refresh from PayPal**. For a dispute awaiting your response, click **Build evidence**, review and edit the draft, then submit it. The generated tracking and chat are simulated demo data.

To clear locally saved orders, stop the server and run this in PowerShell from the project folder:

```powershell
Set-Content -Path .\data\orders.json -Value '[]'
```

Restart with `node server.js`. This clears Seller Shield's local records only; it does not delete PayPal sandbox transactions or disputes. The four sample history orders will still appear.

---

## Limitations

- Sandbox only. No real money moves.
- Sample sales history, dispute tracking, and chat are simulated; distance is approximate, as described above.
- Orders are saved locally, not in a database. Clearing `data/orders.json` removes local order records, but not PayPal sandbox transactions.
- A sandbox order must be captured within about 3 hours of creation.
- Risk rules are hand-written heuristics, not a trained fraud model, and need real data and evaluation before any production use.
- AI output can be wrong. The seller must review and make all decisions.
- Simulated tracking and chat are for demonstration only and must not be used as real-world dispute evidence.

## Troubleshooting

- **Orders show "Rule-based summary (AI was unavailable)":** check the terminal for lines starting with `[ai]`. Common causes are a wrong `GEMINI_MODEL`, missing/invalid key, or a rate limit.
- **An order is waiting for buyer payment:** open the buyer checkout link and approve it with the sandbox Personal account.
- **Capture says it is waiting for the buyer:** complete buyer approval on PayPal, then click **Retry capture**.
- **Capture status is pending:** turn off Payment Review on the sandbox Business account.
- **Port already in use:** another copy of the server is running. Stop it and start again.

## License

MIT. See [LICENSE](LICENSE).

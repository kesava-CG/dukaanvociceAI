# dukaanvociceAI
Voice-Based AI Business Assistant for Indian Small Businesses
# DukaanVoiceAI 🇮🇳
### A Voice-Based AI Business Assistant for India's Small Businesses

**Empowering Kirana Stores and Medical Pharmacies Through Conversational AI**

DukaanVoiceAI is an AI-powered, voice-first business management assistant designed for small business owners in India. It enables shopkeepers to manage inventory, sales, purchases, expenses and business analytics through natural voice conversations instead of complicated applications or manual record-keeping.

Our mission is simple: **Technology should understand shopkeepers, not force shopkeepers to understand technology.**

---

## 🚨 Problem Statement

Millions of small business owners in India manage their daily operations manually.

Common challenges include:

- Difficulty tracking inventory and stock availability.
- Missed sales and purchase records during busy hours.
- Manual calculation of revenue and expenses.
- Difficulty managing customer credit.
- Language barriers in conventional business applications.
- Time-consuming record maintenance.

These challenges affect both Kirana stores and medical pharmacies.

## 💡 Our Solution

DukaanVoiceAI provides a conversational interface through which shopkeepers can communicate naturally in Telugu, English and Telugu-English mixed language.

Shopkeepers can simply speak or type commands.

**Examples:**

- "I sold ten packets of rice for five hundred rupees."
- "Nenu rendu kilograms kandi pappu konnanu."
- "Show me which products are running low."
- "How much did I earn today?"
- "Add twenty strips of paracetamol to inventory."

The system interprets the request, processes the corresponding business operation and provides a conversational response.

---

## ✨ Key Features

### 1. Voice-Based Business Management
- Natural-language interaction.
- Voice and text-based commands.
- Telugu-English code-mixed communication.
- Conversational business operations.

### 2. Intelligent Inventory Management
- Product registration.
- Stock additions and deductions.
- Purchase and sales tracking.
- Low-stock identification.
- Product aliases and alternative expressions.

### 3. Sales and Financial Management
- Daily sales tracking.
- Purchase records.
- Expense management.
- Revenue calculations.
- Transaction history.
- Indian Rupee (₹) formatting.

### 4. Kirana Store Support
- Grocery inventory.
- Vegetables and fruits.
- Rice, pulses and spices.
- Product aliases in regional languages.

### 5. Medical Pharmacy Support
- Medicine inventory.
- Tablet and strip-level stock tracking.
- Purchase and sales records.
- Medicine availability information.

### 6. Professional Business Dashboard
- Business overview.
- Sales and purchase analytics.
- Inventory insights.
- Seven-day sales visualization.
- Transaction history.
- Dashboard updates based on recorded business data.

### 7. Conversational Intelligence
- Natural-language command understanding.
- Context-aware conversations.
- Telugu-English interaction.
- Responses designed around shopkeeper language.

---

## 🧠 Technology Stack

| Component | Technology |
|---|---|
| Backend | Python |
| API Framework | FastAPI |
| Frontend | HTML, CSS, JavaScript |
| Database | SQLite |
| Data Processing | Python |
| AI Intelligence | Local intelligence and intent-processing components |
| Visualization | JavaScript charts |
| Containerization | Docker |
| Version Control | Git and GitHub |

---

## 🏗️ System Architecture

```text
          SHOPKEEPER
               |
               v
       VOICE / TEXT INPUT
               |
               v
     LANGUAGE UNDERSTANDING
               |
               v
      INTENT IDENTIFICATION
               |
               v
       BUSINESS PROCESSING
               |
        +------+------+
        |             |
        v             v
    INVENTORY      FINANCIALS
        |             |
        +------+------+
               |
               v
          DATABASE
               |
               v
       ANALYTICS ENGINE
               |
               v
     PROFESSIONAL DASHBOARD
               |
               v
     CONVERSATIONAL RESPONSE
```

---

## 🚀 Installation and Setup

### Prerequisites

- Python 3.10+
- Git
- Docker (optional)

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/DukaanVoiceAI.git
cd DukaanVoiceAI
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment

Windows:

```powershell
.venv\Scripts\activate
```

Linux/macOS:

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure environment variables

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

### 6. Start the application

Use the launch command specified by the project configuration.

For the FastAPI application:

```bash
uvicorn app.main:app --host 127.0.0.1 --port 3000
```

Open:

http://127.0.0.1:3000

---

## 🐳 Docker Deployment

Build and start the application:

```bash
docker compose up --build
```

Stop the application:

```bash
docker compose down
```

Do not use `docker compose down -v` if you need to preserve database volumes.

---

## 🔐 Safety and Security

DukaanVoiceAI follows these principles:

- Validate business commands before database modifications.
- Avoid unintended inventory deductions.
- Maintain transaction consistency.
- Protect environment variables and credentials.
- Avoid publishing private business information.
- Do not provide medical diagnosis or treatment recommendations.
- Treat medicine inventory management separately from medical advice.
- Use recorded business data for dashboard calculations.

---

## 🧪 Testing

Run the automated test suite:

```bash
python -m unittest discover -s tests -v
```

Tests cover the available conversation, parsing, intelligence, transaction and dashboard functionality.

---

## 🌍 Vision and Impact

DukaanVoiceAI aims to make digital business management accessible to India's small retailers.

Instead of expecting shopkeepers to learn complex applications, we build technology that understands their everyday language.

Potential impact:

- Reduced manual record-keeping.
- Better inventory visibility.
- Improved business tracking.
- More accessible digital tools.
- Support for regional-language interaction.

**Our vision is to make AI accessible to every small business, regardless of technical knowledge or language.**

---

## 🔮 Future Enhancements

- Additional Indian regional languages.
- Improved speech recognition.
- Advanced business forecasting.
- Customer credit management.
- Offline-first capabilities.
- Multi-store management.
- Advanced pharmacy inventory workflows.

---

## 👥 Project

**Project Name:** DukaanVoiceAI  
**Version:** V4.4  
**Category:** Artificial Intelligence / Voice-Based Business Automation  
**Target Users:** Kirana Store Owners and Medical Pharmacy Owners  
**Repository:** Public GitHub Repository

---

## 📄 License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

### Built with ❤️ for India's Small Businesses

**DukaanVoiceAI — Your Shop. Your Voice. Your Business.**

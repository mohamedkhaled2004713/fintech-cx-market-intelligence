# 🏦 FinTech CX & Financial Intelligence Platform (Phase 1 MVP)

منصة متكاملة لخدمة العملاء الذكية والتحليلات المالية لشركات التمويل والتقسيط، تجمع بين **ChromaDB Hybrid RAG** و **Google Gemini** وحاسبة **Python Decimal** الدقيقة مع فصل كامل بين واجهة العميل ولوحة الموظفين.

---

## ✨ المميزات الرئيسية

- **🔐 فصل الصلاحيات (Login Gate):**
  - **العميل (`client` / `123`):** الشات الذكي + 6 اختصارات خدمات سريعة + نظام الأقساط وجدول مواعيد السداد + تقييم الخدمة.
  - **الموظف (`staff` / `admin`):** قاعدة المعرفة (ChromaDB RAG) + أداة تحليل التذاكر + طابور المراجعة البشرية (HITL) + لوحة الذكاء والأرباح والتنبؤ بالتارجت + لوحة تقييمات العملاء + مؤشرات السوق + سجل المعاملات.
- **🧠 ChromaDB Hybrid RAG:** تقطيع مستندات السياسات (`.md`, `.docx`, `.pdf`) وفهرستها في ChromaDB + TF-IDF مع عزل تام لكل مؤسسة (`tenant_id`).
- **🧮 حاسبة أقساط وجدول سداد دقيق (`Decimal`):** تقسيط من 3 شهور حتى 120 شهرًا (10 سنوات) مع جدول مواعيد السداد الشهري ومعالجة البيانات بـ Pandas + NumPy.
- **💹 لوحة الأرباح وتحقيق التارجت والتنبؤ:** مقارنة الأرباح الشهرية والسنوية بالتارجت + التنبؤ بنهاية السنة + توصيات ذكية.

---

## 🚀 طريقة التشغيل (Setup & Run)

### 1. تثبيت المكتبات
```bash
git clone <REPO_URL>
cd FINTECH_CX_MARKET_INTELLIGENCE
pip install -r requirements.txt
```

### 2. إعداد مفتاح Gemini (اختياري — يوجد وضع Offline Fallback تلقائي بدونه)
**Windows PowerShell:**
```powershell
$env:GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
```

**Linux / macOS:**
```bash
export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
```

### 3. تشغيل المنصة (Backend + Frontend)
```bash
python run.py
```
- **الواجهة (Streamlit UI):** `http://127.0.0.1:8501`
- **الخادم (FastAPI Docs):** `http://127.0.0.1:8000/docs`

### 4. تشغيل الاختبارات
```bash
python -m pytest tests/ -v
```

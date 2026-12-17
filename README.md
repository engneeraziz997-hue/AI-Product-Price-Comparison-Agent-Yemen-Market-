
# وكيل مقارنة أسعار المنتجات بالذكاء الاصطناعي — السوق اليمني

![Python](https://img.shields.io/badge/Python-3.11.9-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/Framework-LangChain-1C3C3C)
![OpenRouter](https://img.shields.io/badge/LLM-OpenRouter%20%7C%20gpt--oss--120b-6E56CF)
![Tavily](https://img.shields.io/badge/Search-Tavily%20API-FF6B00)
![Telegram](https://img.shields.io/badge/Channel-Telegram%20Bot%20API-26A5E4?logo=telegram&logoColor=white)
![SMTP](https://img.shields.io/badge/Channel-Gmail%20SMTP-EA4335?logo=gmail&logoColor=white)

## نظرة عامة (Overview)

وكيل ذكاء اصطناعي مستقل يعتمد على آلية **استدعاء الأدوات (Tool-Calling AI Agent)**، مبني باستخدام **Python** و **LangChain** لاسترجاع أسعار المنتجات والتحقق منها ومقارنتها وإرسال تقاريرها في **السوق اليمني**.

يعالج النظام مشكلتين شائعتين في أنظمة أبحاث السوق المعتمدة على النماذج اللغوية الكبيرة (LLMs):
1. **الهلوسة الزمنية (Temporal Hallucination):** التعامل مع العروض والأسعار القديمة على الويب باعتبارها أسعار اليوم.
2. **خلط الطرازات والعملات:** الدمج بين فئات أجهزة مختلفة أو تجاهل ديناميكية التسعير المزدوج (**الريال اليمني YER مقابل الدولار الأمريكي USD**) وتباين أسعار الصرف بين المناطق (**صنعاء وعدن**).

ينسّق الوكيل عملية البحث اللحظي في الويب، وربط البيانات بالطابع الزمني الفعلي للنظام، وبناء المقارنات المنظمة، ثم التوزيع عبر قنوات متعددة (**تقارير عربية عبر الطرفية وتيليجرام**، و**تقارير تنفيذية إنجليزية عبر البريد الإلكتروني**).

---

## المعمارية الهندسية (System Architecture)

```text
┌───────────────────────────┐
│        طلب المستخدم       │
└─────────────┬─────────────┘
              ▼
┌───────────────────────────────────────────┐
│     منسّق وكيل LangChain (Orchestrator)    │
│  النموذج: openai/gpt-oss-120b (temp = 0)  │
│  نقطة النهاية: OpenRouter API             │
└──────┬──────────┬──────────┬──────────┬───┘
       │          │          │          │
       ▼          ▼          ▼          ▼
  ┌────────┐ ┌─────────┐ ┌────────┐ ┌──────────┐
  │get_time│ │web_search│ │send_   │ │send_     │
  │        │ │ (Tavily)│ │telegram│ │email     │
  └───┬────┘ └────┬────┘ └───┬────┘ └────┬─────┘
      │           │          │           │
      ▼           ▼          ▼           ▼
 ساعة النظام  بحث الويب   تيليجرام     Gmail
  (ديناميكي)  (depth=adv) Bot API    SMTP:587

```

### مسار التنفيذ (Execution Workflow)

1. **الربط الزمني (Temporal Grounding):** يستدعي الوكيل أداة `get_time` قبل أي استعلام تسعير لاعتماد الطابع الزمني الديناميكي للنظام كمرجع وحيد.
2. **الاسترجاع الحي (Live Retrieval):** ينفّذ الوكيل أداة `web_search` عبر Tavily (`search_depth="advanced"`, `max_results=5`) لاستهداف السوق اليمني وأسعار الصرف المحدثة.
3. **التحقق والتوحيد (Verification & Normalization):**
* فرض الفصل الصارم بين الطرازات والفئات (مثل: `Samsung Galaxy S24` ≠ `S24+` ≠ `S24 Ultra`).
* الحفاظ على نطاقات الأسعار (Ranges) والأسعار الابتدائية بدلاً من تحويلها إلى أرقام دقيقة مختلقة.
* التمييز الواضح بين `CURRENT_DATE` (ناتج أداة الوقت) و`PRICE_DATE` (تاريخ نشر أو تحديث السعر في المصدر).


4. **التوزيع متعدد القنوات (Multi-Channel Dispatch):**
* إخراج ملخصات عربية منظمة إلى الطرفية (Terminal) وتيليجرام.
* توليد تقارير إنجليزية موجزة ومنظمة عند طلب الإرسال عبر البريد الإلكتروني صراحةً.



---

## مواصفات الأدوات (Tooling Specification)

| اسم الأداة | التوقيع البرمجي (Signature) | المسؤولية التقنية |
| --- | --- | --- |
| `get_time` | `() -> str` | إرجاع الطابع الزمني المحلي الحالي (`YYYY-MM-DD HH:MM:SS`) كمصدر وحيد للوقت. |
| `web_search` | `(query: str) -> str` | تغليف `TavilySearch` (`topic="general"`, `search_depth="advanced"`, `max_results=5`). |
| `send_telegram_message` | `(message: str) -> str` | إرسال التقارير العربية بترميز UTF-8 عبر واجهة Telegram Bot REST API (`POST /sendMessage`). |
| `send_email` | `(receiver_email: str, subject: str, message: str) -> str` | إرسال تقارير إنجليزية بصيغة MIME UTF-8 عبر بروتوكول TLS (`smtp.gmail.com:587`). |

---

## هندسة الأوامر وضوابط الدقة (Prompt Engineering & Guardrails)

يعمل الوكيل عند درجة حرارة `temperature=0` لضمان أعلى قدر من الثبات (Determinism)، ويلتزم بعقد نظام مكون من **20 قاعدة صارمة** تغطي:

* **منع افتراض التواريخ:** حظر كتابة تواريخ ثابتة أو تخمينها.
* **إدارة العملات الإقليمية:** عرض الأسعار بـ **الريال اليمني (YER)** و**الدولار الأمريكي (USD)** مع اشتراط البحث عن سعر صرف حديث والتمييز بين سوق صنعاء وعدن عند اللزوم.
* **سلامة المواصفات والفئات:** منع مقارنة أجهزة مختلفة في السعة التخزينية أو الذاكرة أو الضمان أو الحالة (جديد/مستعمل).
* **توطين المخرجات حسب القناة:** فصل لغة الاستدلال (تعليمات إنجليزية) عن لغة المخرجات (عربية للطرفية وتيليجرام، وإنجليزية فقط للبريد الإلكتروني).

---

## هيكل المشروع (Project Structure)

```text
price-comparison-agent/
├── price_comparison_agent_yemen.ipynb   # الدفتر الرئيسي للتنفيذ
├── requirements.txt                     # الاعتماديات والمكتبات
├── .env                                 # الأسرار ومفاتيح الـ API (مُدرج في .gitignore)
├── .gitignore
└── README.md                            # التوثيق التقني

```

---

## الإعداد والتشغيل (Configuration & Deployment)

### 1. المتطلبات الأساسية

* Python `3.11.9`
* مفاتيح API فعّالة لـ **OpenRouter** و **Tavily**
* رمز بوت تيليجرام (Bot Token) ومعرّف المحادثة (Chat ID)
* حساب Gmail مع تفعيل **كلمة مرور التطبيقات (App Password)**

### 2. متغيرات البيئة (`.env`)

أنشئ ملفاً باسم `.env` في المجلد الجذري للمشروع:

```env
OPENROUTER_API_KEY=your_openrouter_api_key
TAVILY_API_KEY=your_tavily_api_key

TELEGRAM_BOT_TOKEN=your_telegram_bot_token
TELEGRAM_CHAT_ID=your_telegram_chat_id

SENDER_EMAIL=your_email@gmail.com
SENDER_PASSWORD=your_gmail_app_password

```

### 3. التثبيت والتنفيذ

```bash
git clone https://github.com/engneeraziz997-hue/AI-Product-Price-Comparison-Agent-Yemen-Market-.get
cd AI-Product-Price-Comparison-Agent-Yemen-Market-
pip install -r requirements.txt

```

افتح ملف `price_comparison_agent_yemen.ipynb`، وحدّث البريد الإلكتروني المستهدف في خلية الاستدعاء (`your_email@gmail.com`)، ثم نفّذ الخلايا بالترتيب.

---

## مثال على التشغيل والمخرجات

**الاستدعاء:**

```python
result = agent.invoke({
    "messages": [
        {
            "role": "user",
            "content": """
Check the price of the Samsung Galaxy S24 Ultra in Yemen.
Send the price report to my Telegram.
Also send the same report by email to your_email@gmail.com.
"""
        }
    ]
})
print(result["messages"][-1].content)

```

**مخرجات الطرفية (Terminal Output):**

```text
تم إرسال تقرير مقارنة الأسعار إلى الإيميل وتم إرسال ملخصه إلى تيليجرام.

```

---

## خارطة التطوير الهندسية (Engineering Roadmap)

* **طبقة واجهة برمجية (API Layer):** إتاحة الوكيل عبر **FastAPI** مع مهام خلفية غير متزامنة (Async Background Tasks) ومخرجات منظمة باستخدام **Pydantic**.
* **التخزين والسلاسل الزمنية:** حفظ لقطات الأسعار التاريخية في **PostgreSQL** لدعم تحليل الاتجاهات وتنبيهات انخفاض الأسعار.
* **موصلات المصادر المحلية:** بناء أدوات ربط مخصصة للمتاجر الإلكترونية اليمنية الموثوقة.
* **المراقبة والتتبع (Observability):** دمج **LangSmith** لتتبع استدعاءات الأدوات وقياس الاستهلاك وزمن الاستجابة.

---


## الرخصة (License)

هذا المشروع مرخّص بموجب **رخصة MIT (MIT License)**).

## المطور

**عبدالعزيز الزمر (Abdulaziz Al-Zomor)**

**مطور أنظمة ذكاء اصطناعي وواجهات خلفية (AI Systems & Backend Developer)**

متخصص في بناء وكلاء الذكاء الاصطناعي الإنتاجيين، وأنظمة الـ RAG، وأتمتة مسارات العمل، وتطوير الواجهات الخلفية القابلة للتوسع باستخدام Python و LangChain و FastAPI وتكاملات RESTful APIs.

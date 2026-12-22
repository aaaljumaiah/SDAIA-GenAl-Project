# Lab 03 — Improving a RAG-Powered Assistant with LangChain
## تحسين مساعد خدمة عملاء يعتمد على RAG باستخدام LangChain

مشروع عملي ضمن برنامج **تطوير حلول الذكاء الاصطناعي التوليدي** — أكاديمية سدايا (درب).
يطوّر مساعد خدمة عملاء شركة «درب» للمواصلات باستخدام تقنية **RAG** (الاسترجاع المعزّز بالتوليد) ومكوّنات **LangChain** الجاهزة.

A hands-on lab that upgrades the "Darb" customer-service assistant using Retrieval-Augmented Generation (RAG) with ready-made LangChain components.

---

## وش يسوّي المشروع؟ | What it does

- **تقطيع المستندات (Chunking):** تقسيم سياسات «درب» إلى مقاطع (500 حرف، تداخل 100) مع رقم مقطع ومصدر لكل مقطع.
- **قاعدة متجهات (Vector Store):** بحث دلالي باستخدام Chroma وتضمينات متعددة اللغات.
- **بحث هجين (Hybrid Search):** دمج البحث الدلالي + BM25 (كلمات حرفية) عبر `EnsembleRetriever` بأوزان 0.6 / 0.4.
- **استشهادات (Citations):** كل إجابة تذكر رقم المقطع وملف المصدر.
- **ترسيخ (Grounding):** الإجابة من المستندات فقط، وطلب توضيح عند الغموض.
- **ذاكرة محادثة (Conversational Memory):** فهم أسئلة المتابعة مثل «للطلاب؟».
- **تقييم قبل/بعد (Before vs. After Evaluation):** مقارنة يدوية لجودة الاسترجاع والإجابات.
- **واجهة تفاعلية (Gradio):** مساعد محادثة تجريبي.

---

## طريقة التشغيل | How to run

1. افتح الملف `Darb_RAG_Improved_LangChain_Solved.ipynb` في **Google Colab**.
2. أضف `GROQ_API_KEY` في **Colab Secrets**.
3. شغّل الخلايا من الأعلى للأسفل (GPU اختياري).

---

## المكوّنات التقنية | Tech stack

LangChain · Chroma · BM25 · HuggingFace Embeddings · Groq (gpt-oss-20b) · Gradio

---

## الملفات | Files

| الملف | الوصف |
|------|-------|
| `Darb_RAG_Improved_LangChain_Solved.ipynb` | دفتر المشروع الكامل المحلول |
| `README.md` | هذا الملف |

---

**إعداد:** عبدالرحمن صالح الجميعة — هندسة البرمجيات
**البرنامج:** أكاديمية سدايا · تطوير حلول الذكاء الاصطناعي التوليدي

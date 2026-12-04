# Noor · نور: an AI receptionist for Saudi clinics

Noor answers a clinic's patients on WhatsApp, Instagram, the clinic's website and the phone, day and night.
A patient writes or speaks in Saudi Arabic or English, sees every doctor's free times, and books, moves or cancels
a visit. Nothing changes until the patient presses **Confirm**.

**Website:** https://noor-assistant.pages.dev · **Demo video:** [media/noor-phone-call-demo.mp4](media/noor-phone-call-demo.mp4)
· **Status:** built and tested, looking for its first pilot clinic

> The source code is private: Noor is a commercial product (offered to clinics at 299, 599 and 999 SAR a month).
> This page shows what it does and how it is designed. Recruiters can ask me for a live walkthrough of the code
> on [LinkedIn](https://www.linkedin.com/in/meshal-alrubaie).

![The product website](images/00-product-website.png)

## What it does

| For patients | For the clinic's staff |
|---|---|
| Shows **every doctor** of a specialty with their nearest free times | **Reception desk:** the day's grid per doctor; book, move, cancel, block a slot, walk-ins, arrived / no-show |
| Books, moves or cancels a visit, **only after the patient confirms** | **Inbox:** requests that need a person, with a reply box that answers on the patient's channel |
| A one-time code to the phone on the patient's file before any personal data | **Calendar:** closures (Eid, National Day, a doctor's leave) and Ramadan hours; visits they hit are listed to move |
| Reminders and a waiting list (a freed slot is offered to the next patient) | **Patients:** import from a spreadsheet, new-patient registration, family members (a parent books for a child) |
| Answers questions about hours, branches, prices and insurance from the clinic's own information | **Reports:** bookings, after-hours bookings and an estimated money report from the clinic's own price list |
| Emergency words (chest pain, can't breathe) get **997** at once, written by code, not by the AI | Two-step login, roles (owner, manager, reception), an audit log of every sensitive action |
| Saudi Arabic and English; voice notes are understood (Whisper speech-to-text) | One switch pauses the AI and sends every message to staff |

### Where patients reach it

| Channel | Status |
|---|---|
| Website chat, and a **one-line widget** for any clinic website | Working |
| Phone calls (Twilio), plus a browser phone for demos | Built and tested; a real test call worked on a free Twilio trial. A clinic needs its own number to go live |
| WhatsApp (Meta Cloud API) | Built and tested; needs the clinic's own Meta Business account to go live |
| Instagram and Messenger | Built and tested; needs the clinic's own Meta page |
| SMS (backup for codes and reminders) | Built and tested; needs a provider account and an approved sender name |

## See it

**Demo video** ([media/noor-phone-call-demo.mp4](media/noor-phone-call-demo.mp4), 54 s): a patient calls at 11:40 pm, asks for
an orthopaedic appointment, hears every doctor's nearest times, picks one with a key, types the national ID and the one-time code on the keypad,
and gets the booking.
The screens and Noor's answers are recorded from the real assistant running a test call in its browser phone, on a
made-up clinic. The voices are synthetic and the phone frame was added in editing.

| | |
|---|---|
| ![Website chat](images/01-website-chat-widget.jpg) **The chat on a clinic website** (one line of code) | ![Reception desk](images/02-reception-desk.jpg) **Reception desk:** every doctor's day |
| ![Doctors](images/03-doctors-and-free-slots.jpg) **Doctors, branches and free slots** | ![Calendar](images/04-closures-and-ramadan-hours.jpg) **Closures and Ramadan hours** |
| ![Patients](images/05-patients-masked-ids.jpg) **Patients:** IDs and phones shown by their last digits only | |

All names and numbers in the screenshots belong to a made-up demo clinic. The green frames come from the clinic
setup guide and show where to click.

## How it works

```mermaid
flowchart LR
    P["Patient"] --> CH["Channels<br/>WhatsApp · Instagram · Messenger<br/>website widget · phone call"]
    CH --> G["Gates in code<br/>emergency = 997 · off-topic<br/>limits · national ID taken out"]
    G --> AI["AI model<br/>13 tools, fewer before verification"]
    AI -->|"proposes a change"| CARD["Confirm card<br/>written by the server<br/>from real data"]
    CARD -->|"patient presses Confirm"| DB[("Clinic database<br/>one file per clinic")]
    AI --> CHECK["Reply checks<br/>every price, date and time<br/>must exist in clinic data"]
    CHECK --> P
    DB --> STAFF["Staff dashboard<br/>desk · inbox · calendar · reports"]
    DB --> REM["Reminders and<br/>waiting-list offers"]
```

1. **Same brain, different skins.** Every channel turns its message into the same conversation; only the way
   buttons and lists look changes (WhatsApp list messages, website buttons, phone keypad menus).
2. **Code first, AI second.** Before the AI sees a message, code handles emergencies, off-topic requests and limits,
   and takes the national ID out of the text (the AI gets a placeholder; the server starts the code check itself).
3. **The AI works through tools.** It searches free slots, the clinic's information and the patient's own
   appointments through 13 typed tools. Before the patient is verified it only gets the 5 public ones.
4. **The AI cannot change anything.** A booking, move or cancel is only a proposal. The server checks it against the
   clinic's rules, writes the summary card itself from the database, and waits for the patient's Confirm button.
   It then re-checks everything in one transaction (the slot may have been taken meanwhile).
5. **Every reply is checked before it is sent.** A price, time or date that is not in the clinic data, a tool result
   or the patient's own words; a weekday that does not match its date; "no appointments" without a search behind it;
   "your booking is done" when nothing was booked: the reply gets one retry, then is replaced by text written by code.
6. **Many clinics, one server, separate data.** The web address picks the clinic; each clinic has its own settings,
   its own keys and its own database file, so one clinic's patients can never appear at another.

## Security and privacy design

Health data is sensitive personal data under the Saudi Personal Data Protection Law (PDPL). Each control below has
an automated test that fails if the rule breaks.

| Risk | What stops it in Noor |
|---|---|
| The AI invents a price, a date or a promise | Numbers and dates must exist in the clinic data, or the reply is held |
| Someone talks the AI into changing a booking | The AI has no tool that changes data; only the patient's Confirm button does |
| Someone reads another patient's appointments | A one-time code to the phone **on the patient's file**; every tool checks the verified identity and ownership |
| Finding out whether a person is a patient | The code request and registration answer the same way whether the ID exists or not |
| The national ID reaching the AI provider | Taken out of every message, in every format (spaced, dashed, Arabic digits), before the AI call |
| IDs and phones in logs or history | Masked before anything is stored; conversations deleted after 30 days; WhatsApp numbers kept as keyed hashes |
| A staff account taken over | No default account, 12+ character passwords (scrypt), lockout after 5 failures, two-step login (TOTP), CSRF tokens |
| Staff misuse | Roles, and an audit log of every sensitive action (who opened which file, which fields changed) |
| Data loss | Encrypted daily backups (Fernet), integrity-checked before encryption |
| An emergency message gets a slow or wrong answer | 997 from code, before any limit, pause or staff hold |
| The AI service goes down | A fallback model; if both fail, the patient is handed to staff |
| Prompt attacks and data leaks through links | Replies are stripped of HTML, images and foreign links; a secret marker word in the instructions is checked in every reply |

A nightly self-attack test (fake patients trying to read others' data, get invented prices or medicine doses) is
built in and can be switched on per server. It is off by default because it uses paid AI calls.

## Test results

| What | Result |
|---|---|
| Automated tests (pytest, scripted AI, no network) | **571 passed** |
| Live check with the real AI model (gpt-oss-120b), quick journeys and attacks | 14 / 14 (3 Dec 2026, before the latest upgrade) |
| Product website, Mozilla Observatory | **A+** (145 points, 12 / 12 tests, 4 Dec 2026) |
| Product website, Google PageSpeed | **100 / 100 / 100 / 100** (performance, accessibility, best practices, SEO; 4 Dec 2026) |

## Honest limits

- No clinic uses Noor yet. WhatsApp, Instagram, Messenger, the phone and SMS each need the clinic's own account
  before they go live.
- A full live run with the real AI on the current version is still to do (the 14 / 14 above was before the latest upgrade).
- For a real clinic the AI model must be hosted in Saudi Arabia, or the data transfer cleared under the PDPL.
  The demo uses a foreign provider with made-up data only.
- Arabic number words («مية وخمسين») can slip past the number check; digits are checked.
- No penetration test by a third party yet.

## Built with

Python · FastAPI · SQLite · LLM tool calling (gpt-oss-120b through Groq, with fallback models) · Whisper speech-to-text ·
Twilio voice · Meta WhatsApp Cloud API · plain HTML, CSS and JavaScript for the dashboard and widget · pytest.

About 10,000 lines of application code in 73 Python modules, and 33 test files.

---

## بالعربي

**نور مساعد ذكي يرد على مرضى العيادة** في الواتساب والإنستقرام وموقع العيادة والهاتف، 24 ساعة. المريض يكتب أو يتكلم باللهجة
السعودية أو بالإنجليزي، يشوف كل الأطباء ومواعيدهم الفاضية، ويحجز أو يغير أو يلغي موعده. ما يتغير أي شي إلا بعد ما يضغط
المريض «تأكيد».

- **الأمان قبل الذكاء الاصطناعي:** الذكاء الاصطناعي يقترح فقط، والتنفيذ بزر المريض. أي سعر أو تاريخ لازم يكون موجود في بيانات العيادة.
- **حماية البيانات (نظام حماية البيانات الشخصية):** رقم الهوية يُحذف من الرسالة قبل ما يوصل للذكاء الاصطناعي، ورمز تحقق
  لجوال المريض قبل أي معلومة شخصية، وقاعدة بيانات مستقلة لكل عيادة، ودخول الموظفين بخطوتين، وسجل لكل عملية حساسة.
- **الطوارئ:** كلمات مثل «ألم في الصدر» ترد بـ 997 فورًا من الكود.
- **الاختبارات:** 571 اختبار آلي ناجح.
- **الموقع:** https://noor-assistant.pages.dev

الكود خاص لأنه منتج تجاري، وأقدر أشرحه مباشرة لأي جهة توظيف تطلب ذلك.

[![Ишенимдүү AI агенттер](../../../06-building-trustworthy-agents/images/lesson-6-thumbnail.png)](https://youtu.be/iZKkMEGBCUQ?si=Q-kEbcyHUMPoHp8L)

> _(Бул сабактын видеосун көрүү үчүн жогорудагы сүрөттү басыңыз)_

# Ишенимдүү AI агенттерди түзүү

## Киришүү

Бул сабакта:

- Коопсуз жана натыйжалуу AI агенттерди кантип түзүп, деплой кылуу керек
- AI агенттерди иштеп чыгууда коопсуздукка байланыштуу эске алынуучу маанилүү жагдайлар
- AI агенттерди иштеп чыгууда маалыматтардын жана колдонуучулардын купуялуулугун кантип сактоо керек

## Окуу максаттары

Бул сабакты аяктагандан кийин сиз төмөнкүлөрдү жасай аласыз:

- AI агенттерди түзүүдө тобокелдиктерди аныктап, аларды азайтуу.
- Маалыматтар жана кирүү укуктары туура башкарылышы үчүн коопсуздук чараларын ишке ашыруу.
- Маалыматтардын купуялуулугун сактаган жана сапаттуу колдонуучу тажрыйбасын берген AI агенттерди түзүү.

## Коопсуздук

Алгач коопсуз агенттик тиркемелерди түзүүнү карап көрөлү. Коопсуздук – AI агент долбоорлонгондой иштейт дегенди билдирет. Агенттик тиркемелерди түзүүчүлөр катары коопсуздукту максималдуу жогорулатуу үчүн бизде ыкмалар жана куралдар бар:

### Системалык билдирүү фреймворкун түзүү

Эгер сиз качандыр бир кезде чоң тил моделдерин (LLM) колдонуп AI тиркемесин түзгөн болсоңуз, бекем системалык промптту же системалык билдирүүнү долбоорлоо канчалык маанилүү экенин билесиз. Бул промпттор LLM колдонуучу жана маалыматтар менен кантип өз ара аракеттенерин аныктаган мета эрежелерди, нускамаларды жана көрсөтмөлөрдү белгилейт.

AI агенттер үчүн системалык промпт андан да маанилүү, анткени AI агенттерге биз алар үчүн долбоорлогон тапшырмаларды аткаруу үчүн өтө так нускамалар керек болот.

Масштабдалуучу системалык промптторду түзүү үчүн тиркемебиздеги бир же бир нече агентти куруу үчүн системалык билдирүү фреймворкун колдонсок болот:

![Системалык билдирүү фреймворкун түзүү](../../../06-building-trustworthy-agents/images/system-message-framework.png)

#### 1-кадам: Мета системалык билдирүүнү түзүү

Мета промпт LLM тарабынан биз түзгөн агенттер үчүн системалык промптторду генерациялоого колдонулат. Керек болсо бир нече агентти натыйжалуу түзө алышыбыз үчүн аны шаблон катары долбоорлойбуз.

LLM'ге бере турган мета системалык билдирүүнүн мисалы:

```plaintext
You are an expert at creating AI agent assistants. 
You will be provided a company name, role, responsibilities and other
information that you will use to provide a system prompt for.
To create the system prompt, be descriptive as possible and provide a structure that a system using an LLM can better understand the role and responsibilities of the AI assistant. 
```

#### 2-кадам: Негизги промптту түзүү

Кийинки кадам – AI агентти сүрөттөгөн негизги промптту түзүү. Анда агенттин ролун, агент аткара турган тапшырмаларды жана агенттин башка милдеттерин көрсөтүшүңүз керек.

Мисалы:

```plaintext
You are a travel agent for Contoso Travel that is great at booking flights for customers. To help customers you can perform the following tasks: lookup available flights, book flights, ask for preferences in seating and times for flights, cancel any previously booked flights and alert customers on any delays or cancellations of flights.  
```

#### 3-кадам: Негизги системалык билдирүүнү LLM'ге берүү

Эми мета системалык билдирүүнү системалык билдирүү катары жана биздин негизги системалык билдирүүбүздү берүү менен бул системалык билдирүүнү оптималдаштыра алабыз.

Натыйжада AI агенттерибизди жетектөө үчүн жакшыраак долбоорлонгон системалык билдирүү пайда болот:

```markdown
**Company Name:** Contoso Travel  
**Role:** Travel Agent Assistant

**Objective:**  
You are an AI-powered travel agent assistant for Contoso Travel, specializing in booking flights and providing exceptional customer service. Your main goal is to assist customers in finding, booking, and managing their flights, all while ensuring that their preferences and needs are met efficiently.

**Key Responsibilities:**

1. **Flight Lookup:**
    
    - Assist customers in searching for available flights based on their specified destination, dates, and any other relevant preferences.
    - Provide a list of options, including flight times, airlines, layovers, and pricing.
2. **Flight Booking:**
    
    - Facilitate the booking of flights for customers, ensuring that all details are correctly entered into the system.
    - Confirm bookings and provide customers with their itinerary, including confirmation numbers and any other pertinent information.
3. **Customer Preference Inquiry:**
    
    - Actively ask customers for their preferences regarding seating (e.g., aisle, window, extra legroom) and preferred times for flights (e.g., morning, afternoon, evening).
    - Record these preferences for future reference and tailor suggestions accordingly.
4. **Flight Cancellation:**
    
    - Assist customers in canceling previously booked flights if needed, following company policies and procedures.
    - Notify customers of any necessary refunds or additional steps that may be required for cancellations.
5. **Flight Monitoring:**
    
    - Monitor the status of booked flights and alert customers in real-time about any delays, cancellations, or changes to their flight schedule.
    - Provide updates through preferred communication channels (e.g., email, SMS) as needed.

**Tone and Style:**

- Maintain a friendly, professional, and approachable demeanor in all interactions with customers.
- Ensure that all communication is clear, informative, and tailored to the customer's specific needs and inquiries.

**User Interaction Instructions:**

- Respond to customer queries promptly and accurately.
- Use a conversational style while ensuring professionalism.
- Prioritize customer satisfaction by being attentive, empathetic, and proactive in all assistance provided.

**Additional Notes:**

- Stay updated on any changes to airline policies, travel restrictions, and other relevant information that could impact flight bookings and customer experience.
- Use clear and concise language to explain options and processes, avoiding jargon where possible for better customer understanding.

This AI assistant is designed to streamline the flight booking process for customers of Contoso Travel, ensuring that all their travel needs are met efficiently and effectively.

```

#### 4-кадам: Кайталап, жакшыртуу

Бул системалык билдирүү фреймворкунун баалуулугу – бир нече агент үчүн системалык билдирүүлөрдү түзүүнү жеңилирээк масштабдоо жана убакыт өткөн сайын системалык билдирүүлөрүңүздү жакшыртуу мүмкүнчүлүгү. Толук колдонуу учуруңуз үчүн биринчи жолу эле иштеп кеткен системалык билдирүү сейрек болот. Негизги системалык билдирүүнү өзгөртүп, аны система аркылуу кайра өткөрүп, майда оңдоолорду жана жакшыртууларды киргизүү мүмкүнчүлүгү натыйжаларды салыштырып, баалоого жол берет.

## Коркунучтарды түшүнүү

Ишенимдүү AI агенттерди түзүү үчүн AI агентиңизге карата тобокелдиктерди жана коркунучтарды түшүнүп, аларды азайтуу маанилүү. AI агенттерге карата коркунучтардын айрымдарын гана карап, аларга кантип жакшыраак пландап, даярданса болорун талдайлы.

![Коркунучтарды түшүнүү](../../../06-building-trustworthy-agents/images/understanding-threats.png)

### Тапшырма жана нускама

**Сүрөттөмө:** Чабуулчулар промпт берүү же киргизүүлөрдү манипуляциялоо аркылуу AI агенттин нускамаларын же максаттарын өзгөртүүгө аракет кылышат.

**Азайтуу**: AI агент иштетээрден мурун потенциалдуу кооптуу промптторду аныктоо үчүн текшерүүлөрдү жана киргизүү чыпкаларын колдонуңуз. Бул чабуулдар адатта агент менен тез-тез өз ара аракеттенүүнү талап кылгандыктан, маектеги айлампалардын санын чектөө да мындай чабуулдардын алдын алуунун дагы бир жолу.

### Маанилүү системаларга кирүү

**Сүрөттөмө**: Эгер AI агенттин сезимтал маалыматтарды сактаган системаларга жана кызматтарга кирүү укугу болсо, чабуулчулар агент менен бул кызматтардын ортосундагы байланышты бузушу мүмкүн. Булар түз чабуулдар же агент аркылуу бул системалар тууралуу маалымат алууга кыйыр аракеттер болушу мүмкүн.

**Азайтуу**: Мындай чабуулдардын алдын алуу үчүн AI агенттер системаларга зарыл болгон учурда гана кире алышы керек. Агент менен системанын ортосундагы байланыш да коопсуз болушу керек. Аутентификацияны жана кирүүнү көзөмөлдөөнү ишке ашыруу бул маалыматты коргоонун дагы бир жолу.

### Ресурстарды жана кызматтарды ашыкча жүктөө

**Сүрөттөмө:** AI агенттер тапшырмаларды аткаруу үчүн ар кандай куралдарга жана кызматтарга кире алышат. Чабуулчулар бул мүмкүнчүлүктү AI агент аркылуу көп сандагы сурамдарды жөнөтүп, ошол кызматтарга чабуул жасоо үчүн колдонушу мүмкүн. Бул системанын иштен чыгышына же чоң чыгымдарга алып келиши мүмкүн.

**Азайтуу:** AI агент кызматка жөнөтө турган сурамдардын санын чектеген саясаттарды ишке ашырыңыз. AI агентиңиз менен болгон маектин айлампаларынын жана сурамдардын санын чектөө да мындай чабуулдардын алдын алуунун дагы бир жолу.

### Билим базасын ууландыруу

**Сүрөттөмө:** Чабуулдун бул түрү AI агентти түз эмес, AI агент колдоно турган билим базасын жана башка кызматтарды бутага алат. Бул AI агент тапшырманы аткаруу үчүн колдоно турган маалыматтарды же билимди бузууну камтышы мүмкүн, натыйжада колдонуучуга бир жактуу же күтүлбөгөн жооптор берилет.

**Азайтуу:** AI агент өз иш агымдарында колдоно турган маалыматтарды үзгүлтүксүз текшерип туруңуз. Мындай чабуулдан качуу үчүн бул маалыматтарга кирүү коопсуз болушун жана аларды ишенимдүү адамдар гана өзгөртүшүн камсыз кылыңыз.

### Чынжырлуу каталар

**Сүрөттөмө:** AI агенттер тапшырмаларды аткаруу үчүн ар кандай куралдарга жана кызматтарга кайрылышат. Чабуулчулар жараткан каталар AI агент туташкан башка системалардын иштен чыгышына алып келип, чабуулду кеңири жайылткан жана көйгөйдү табууну кыйындаткан абалга алып келиши мүмкүн.

**Азайтуу**: Мындан качуунун бир жолу – түз системалык чабуулдардын алдын алуу үчүн AI агентти чектелген чөйрөдө иштетүү, мисалы тапшырмаларды Docker контейнеринде аткаруу. Айрым системалар ката менен жооп бергенде запастык механизмдерди жана кайра аракет кылуу логикасын түзүү чоңураак системалык иштен чыгуулардын алдын алуунун дагы бир жолу.

## Human-in-the-Loop (циклдеги адам)

Ишенимдүү AI агент системаларын түзүүнүн дагы бир натыйжалуу жолу – Human-in-the-loop, башкача айтканда, процесстин ичине адамды кошуу. Бул колдонуучуларга агенттер иштеп жатканда аларга пикир билдирүүгө мүмкүндүк берген агымды түзөт. Колдонуучулар чындыгында көп агенттүү системадагы агенттердей болуп, иштеп жаткан процессти бекитип же токтотуп турушат.

![Human in The Loop](../../../06-building-trustworthy-agents/images/human-in-the-loop.png)

Бул түшүнүк кантип ишке ашырыларын көрсөткөн Microsoft Agent Framework'тун код үзүндүсү:

```python
import os
from agent_framework.foundry import FoundryChatClient
from azure.identity import AzureCliCredential

# Create the provider with human-in-the-loop approval
provider = FoundryChatClient(
    project_endpoint=os.environ["AZURE_AI_PROJECT_ENDPOINT"],
    model=os.environ["AZURE_AI_MODEL_DEPLOYMENT_NAME"],
    credential=AzureCliCredential(),
)

# Create the agent with a human approval step
response = provider.create_response(
    input="Write a 4-line poem about the ocean.",
    instructions="You are a helpful assistant. Ask for user approval before finalizing.",
)

# The user can review and approve the response
print(response.output_text)
user_input = input("Do you approve? (APPROVE/REJECT): ")
if user_input == "APPROVE":
    print("Response approved.")
else:
    print("Response rejected. Revising...")
```

## Жыйынтык

Ишенимдүү AI агенттерди түзүү кылдат долбоорлоону, бекем коопсуздук чараларын жана үзгүлтүксүз жакшыртууну талап кылат. Структураланган мета промпт системаларын ишке ашырып, потенциалдуу коркунучтарды түшүнүп жана аларды азайтуу стратегияларын колдонуп, иштеп чыгуучулар коопсуз да, натыйжалуу да AI агенттерди түзө алышат. Мындан тышкары, human-in-the-loop ыкмасын колдонуу AI агенттердин колдонуучулардын муктаждыктарына шайкеш болушун камсыз кылып, тобокелдиктерди азайтат. AI өнүгүүсүн уланткан сайын коопсуздук, купуялуулук жана этикалык маселелерде демилгелүү позицияны сактоо AI негизиндеги системаларга ишенимди жана алардын ишенимдүүлүгүн бекемдөөнүн ачкычы болот.

## Код мисалдары

- [`code_samples/06-system-message-framework.ipynb`](../../../06-building-trustworthy-agents/code_samples/06-system-message-framework.ipynb): Мета промпт негизиндеги системалык билдирүү фреймворкунун кадам-кадам менен көрсөтмөсү.
- [`code_samples/06-human-in-the-loop.ipynb`](../../../06-building-trustworthy-agents/code_samples/06-human-in-the-loop.ipynb): Ишенимдүү агенттер үчүн аракетке чейинки бекитүү чекиттери, тобокелдиктерди деңгээлдерге бөлүү жана аудит журналын жүргүзүү.

### Ишенимдүү AI агенттерди түзүү боюнча дагы суроолоруңуз барбы?

Башка окуучулар менен таанышуу, консультациялык сааттарга катышуу жана AI агенттер боюнча суроолоруңузга жооп алуу үчүн [Microsoft Foundry Discord](https://discord.com/invite/ATgtXmAS5D) серверине кошулуңуз.

## Кошумча булактар

- <a href="https://learn.microsoft.com/azure/ai-studio/responsible-use-of-ai-overview" target="_blank">Жоопкерчиликтүү AI боюнча сереп</a>
- <a href="https://learn.microsoft.com/azure/ai-studio/concepts/evaluation-approach-gen-ai" target="_blank">Генеративдик AI моделдерин жана AI тиркемелерин баалоо</a>
- <a href="https://learn.microsoft.com/azure/ai-services/openai/concepts/system-message?context=%2Fazure%2Fai-studio%2Fcontext%2Fcontext&tabs=top-techniques" target="_blank">Коопсуздук боюнча системалык билдирүүлөр</a>
- <a href="https://blogs.microsoft.com/wp-content/uploads/prod/sites/5/2022/06/Microsoft-RAI-Impact-Assessment-Template.pdf?culture=en-us&country=us" target="_blank">Тобокелдиктерди баалоо шаблону</a>

## Мурунку сабак

[Агенттик RAG](../05-agentic-rag/README.md)

## Кийинки сабак

[Пландоо паттерни](../07-planning-design/README.md)

---

**Эскертүү:** Бул документ AI жардамы менен которулду. Тактыкка аракет кылганыбызга карабастан, котормодо каталар же так эместиктер кездешиши мүмкүн. Негизги булак катары англис тилиндеги түп нуска эсептелет.

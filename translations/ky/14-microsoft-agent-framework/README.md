# Microsoft Agent Framework менен таанышуу

![Agent Framework](../../../14-microsoft-agent-framework/images/lesson-14-thumbnail.png)

### Киришүү

Бул сабакта:

- Microsoft Agent Framework'ту түшүнүү: негизги өзгөчөлүктөрү жана баалуулугу
- Microsoft Agent Framework'тун негизги түшүнүктөрүн изилдөө
- MAF'тын өнүккөн паттерндери: иш агымдары, middleware жана эс тутум

## Окуу максаттары

Бул сабакты аяктагандан кийин сиз төмөнкүлөрдү жасай аласыз:

- Microsoft Agent Framework'ту колдонуп продакшнга даяр AI агенттерди түзүү
- Microsoft Agent Framework'тун негизги мүмкүнчүлүктөрүн агенттик колдонуу учурларыңызга колдонуу
- Иш агымдарын, middleware'ди жана байкоону камтыган өнүккөн паттерндерди колдонуу

## Код мисалдары

[Microsoft Agent Framework (MAF)](https://learn.microsoft.com/en-us/agent-framework/overview/?wt.mc_id=youtube_26688_organicsocial_reactor&pivots=programming-language-python) үчүн код мисалдарын бул репозиторийдеги `xx-python-agent-framework` жана `xx-dotnet-agent-framework` файлдарынан табасыз.

## Microsoft Agent Framework'ту түшүнүү

![Фреймворкка киришүү](../../../14-microsoft-agent-framework/images/framework-intro.png)

[Microsoft Agent Framework (MAF)](https://learn.microsoft.com/en-us/agent-framework/overview/?wt.mc_id=youtube_26688_organicsocial_reactor&pivots=programming-language-python) – AI агенттерди түзүү үчүн Microsoft'тун бирдиктүү фреймворку. Ал продакшнда да, изилдөө чөйрөлөрүндө да кездешкен агенттик колдонуу учурларынын кеңири түрүн чечүү үчүн ийкемдүүлүктү сунуштайт, анын ичинде:

- Кадам-кадам менен иш агымдары керек болгон сценарийлерде **ырааттуу агенттик оркестрация**.
- Агенттер тапшырмаларды бир убакта аткарышы керек болгон сценарийлерде **параллелдүү оркестрация**.
- Агенттер бир тапшырманын үстүндө бирге кызматташа алган сценарийлерде **топтук чат оркестрациясы**.
- Кошумча тапшырмалар аткарылган сайын агенттер тапшырманы бири-бирине өткөрүп берген сценарийлерде **өткөрүп берүү (handoff) оркестрациясы**.
- Менеджер агент тапшырмалардын тизмесин түзүп, өзгөртүп, тапшырманы аткаруу үчүн кошумча агенттердин координациясын башкарган сценарийлерде **Magentic оркестрациясы**.

AI агенттерди продакшнга чыгаруу үчүн MAF төмөнкү мүмкүнчүлүктөрдү да камтыйт:

- OpenTelemetry аркылуу **байкоо**: AI агенттин ар бир аракети, анын ичинде куралдарды чакыруу, оркестрация кадамдары, ой жүгүртүү агымдары жана Microsoft Foundry панелдери аркылуу натыйжалуулукту көзөмөлдөө.
- Агенттерди Microsoft Foundry'де түздөн-түз жайгаштыруу аркылуу **коопсуздук**: ролго негизделген кирүү, жеке маалыматтарды иштетүү жана ичине курулган мазмун коопсуздугу сыяктуу коопсуздук көзөмөлдөрү.
- **Туруктуулук**: Агенттин thread'дери жана иш агымдары тыным алып, улантып жана каталардан калыбына келе алат, бул узакка созулган процесстерге мүмкүндүк берет.
- **Башкаруу**: Тапшырмалар адамдын бекитүүсүн талап кылат деп белгиленген human-in-the-loop иш агымдары колдоого алынат.

Microsoft Agent Framework ошондой эле шайкештикке басым жасайт:

- **Булуттан көз карандысыз** – Агенттер контейнерлерде, жергиликтүү серверлерде жана бир нече ар башка булуттарда иштей алат.
- **Провайдерден көз карандысыз** – Агенттерди Azure OpenAI жана OpenAI сыяктуу сиз жактырган SDK аркылуу түзсө болот.
- **Ачык стандарттарды интеграциялоо** – Агенттер башка агенттерди жана куралдарды табуу жана колдонуу үчүн Agent-to-Agent (A2A) жана Model Context Protocol (MCP) сыяктуу протоколдорду колдоно алышат.
- **Плагиндер жана коннекторлор** – Microsoft Fabric, SharePoint, Pinecone жана Qdrant сыяктуу маалымат жана эс тутум кызматтарына туташса болот.

Бул мүмкүнчүлүктөр Microsoft Agent Framework'тун айрым негизги түшүнүктөрүнө кантип колдонуларын карап көрөлү.

Microsoft Agent Framework кодуңузду жергиликтүү иштетиңиз, аны Microsoft Foundry'ге хостингдеги агент катары деплой кылыңыз же Foundry промпт агентине туташтырыңыз. Промпт агентти колдонуу ошол агенттин оркестрациясын Foundry иштетет дегенди билдирет; хостингдеги агентти деплой кылуу оркестрацияга сиздин кодуңуз ээлик кылып, хостингди Foundry башкарат дегенди билдирет. Фреймворк тандооңузду иштөө чөйрөсү жана хостинг тандоолоруңуздан ажыратуу үчүн [02-сабактагы Microsoft агент түрлөрүнө кыскача серепти](../02-explore-agentic-frameworks/README.md#microsoft-агент-түрлөрүнө-кыскача-сереп) карап чыгыңыз.

## Microsoft Agent Framework'тун негизги түшүнүктөрү

### Агенттер

![Agent Framework](../../../14-microsoft-agent-framework/images/agent-components.png)

**Агенттерди түзүү**

Агент тыянак чыгаруу кызматын (LLM провайдерин), AI агент аткара турган нускамалардын топтомун жана дайындалган `name`'ди (атты) аныктоо аркылуу түзүлөт.
Бул мисалдарды иштетүүдөн мурун курстун көз карандылыктарын орнотуп, [курсту орнотуу колдонмосу](../00-course-setup/README.md) аркылуу Microsoft Foundry долбооруңузду жөндөңүз.

```python
import os

from agent_framework.foundry import FoundryChatClient
from azure.identity import AzureCliCredential
from dotenv import load_dotenv

load_dotenv()

client = FoundryChatClient(
    project_endpoint=os.environ["AZURE_AI_PROJECT_ENDPOINT"],
    model=os.environ["AZURE_AI_MODEL_DEPLOYMENT_NAME"],
    credential=AzureCliCredential(),
)
agent = client.as_agent(
    name="TripRecommender",
    instructions="Recommend destinations based on the traveler's preferences.",
)
```

Өзүнчө Azure OpenAI эндпоинти үчүн [2-сабактагы Azure OpenAI мисалын](../../../02-explore-agentic-frameworks/code_samples/02-python-agent-framework-azure-openai.ipynb) караңыз.

Agent Framework'то эки OpenAI кардары да бар. Алардын айырмасы – кайсы API'ды чакырганында:

• **`OpenAIChatClient`**: Responses API'ды колдонот. Бул курс агенттер жана куралдар үчүн колдонгон жаңыраак API.

• **`OpenAIChatCompletionClient`**: Chat Completions API'ды колдонот. Бул көптөгөн учурдагы тиркемелер дагы эле пайдаланган, "билдирүүлөрдү жөнөтүп, билдирүү алуу" принцибиндеги эскирээк API.

Бул курста эки кардар тең Microsoft Foundry'деги моделдин деплойуна туташат. Аларга [курсту орнотуу колдонмосундагы](../00-course-setup/README.md) `AZURE_OPENAI_ENDPOINT` жана `AZURE_OPENAI_DEPLOYMENT` маанилерин колдонуп, `azure_endpoint` жана `credential` бересиз:

```python
from agent_framework.openai import OpenAIChatClient, OpenAIChatCompletionClient

endpoint = os.environ["AZURE_OPENAI_ENDPOINT"]
deployment = os.environ["AZURE_OPENAI_DEPLOYMENT"]
credential = AzureCliCredential()

responses_agent = OpenAIChatClient(
    model=deployment, azure_endpoint=endpoint, credential=credential
).as_agent(name="WeatherBot", instructions="You are a helpful weather assistant.")
chat_agent = OpenAIChatCompletionClient(
    model=deployment, azure_endpoint=endpoint, credential=credential
).as_agent(name="HelpfulAssistant", instructions="You are a helpful assistant.")
```

Кайсынысын тандаарыңызды билбесеңиз, `OpenAIChatClient`'ти тандаңыз. `model` мааниси – Foundry'деги деплойуңуздун аты, ошондуктан ал OpenAI'дын графигине эмес, [Foundry моделдерин колдонуудан чыгаруу графигине](https://learn.microsoft.com/azure/foundry/openai/concepts/model-retirement-schedule) баш ийет.

OpenAI менен шайкеш Chat Completions эндпоинти үчүн анын базалык URL'ин жана моделин көрсөтүңүз.
Бул [MiniMax](https://platform.minimaxi.com/) мисалы `MINIMAX_API_KEY`'ди да талап кылат.

```python
minimax_agent = OpenAIChatCompletionClient(
    base_url="https://api.minimax.io/v1",
    api_key=os.environ["MINIMAX_API_KEY"],
    model="MiniMax-M3",
).as_agent(name="HelpfulAssistant", instructions="You are a helpful assistant.")
```

A2A протоколун колдонгон алыскы агенттер үчүн [11-сабактагы A2A мисалын](../../../11-agentic-protocols/code_samples/11-a2a-agent-framework.ipynb) караңыз.

**Агенттерди иштетүү**

Толук жооп алуу үчүн `agent.run()` колдонуңуз. Жаңыртууларды келген сайын алуу үчүн `agent.run(..., stream=True)` боюнча цикл жүргүзүңүз.

```python
result = await agent.run("What are good places to visit in Amsterdam?")
print(result.text)
```

```python
async for update in agent.run("What are good places to visit in Amsterdam?", stream=True):
    if update.text:
        print(update.text, end="", flush=True)
```

Агенттин ар бир иштешинде агент колдонгон `max_tokens`, агент чакыра алган `tools` (куралдар) жана ал тургай агент үчүн колдонулган `model` (модель) сыяктуу параметрлерди ылайыкташтыруу үчүн опциялар да болушу мүмкүн.

Бул колдонуучунун тапшырмасын аткаруу үчүн белгилүү моделдер же куралдар керек болгон учурларда пайдалуу.

**Куралдар**

Куралдарды агентти аныктоодо да:

```python
from typing import Annotated

from agent_framework import tool
from pydantic import Field


@tool
def get_attractions(
    location: Annotated[str, Field(description="The city to look up")],
) -> str:
    """Look up attractions in a small example directory."""
    attractions = {"seattle": "Pike Place Market and the Space Needle"}
    return attractions.get(location.strip().lower(), f"No attractions listed for {location}.")


agent_with_tools = client.as_agent(
    instructions="Use the directory to recommend attractions.",
    tools=[get_attractions],
)
```

агентти иштетүүдө да аныктаса болот:

```python
result = await agent.run("What's the best place to visit in Seattle?", tools=[get_attractions])
print(result.text)
```

**Агенттин сессиялары**

Айлампалар бою маектин абалын сактоо үчүн `agent.create_session()` колдонуп, ошол эле сессияны ар бир иштетүүгө бериңиз. Сессиясыз иштетүү кийинки иштетүү менен контекстти бөлүшпөйт.

```python
session = agent.create_session()
await agent.run("I am planning a trip to Amsterdam.", session=session)
response = await agent.run("What should I see on the first day?", session=session)
print(response.text)
```

Андан кийин сессияны кийин колдонуу үчүн сактоо максатында сериялаштыра аласыз:

```python
from agent_framework import AgentSession

saved_session = session.to_dict()
resumed_session = AgentSession.from_dict(saved_session)
```

**Агенттин middleware'и**

Агенттер колдонуучунун тапшырмаларын аткаруу үчүн куралдар жана LLM'дер менен өз ара аракеттенишет. Айрым сценарийлерде бул өз ара аракеттенүүлөрдүн ортосунда бир нерсени аткаргыбыз же көзөмөлдөгүбүз келет. Агенттин middleware'и муну төмөнкүлөр аркылуу жасоого мүмкүндүк берет:

*Функция middleware'и*

Бул middleware агент менен ал чакыра турган функциянын/куралдын ортосунда аракетти аткарууга мүмкүндүк берет. Муну качан колдонорунун мисалы – функция чакыруусун логго жазгыңыз келгенде.

Төмөнкү коддо `next` кийинки middleware же чыныгы функция чакырылышы керекпи, ошону аныктайт.

```python
async def logging_function_middleware(
    context: FunctionInvocationContext,
    next: Callable[[FunctionInvocationContext], Awaitable[None]],
) -> None:
    """Function middleware that logs function execution."""
    # Pre-processing: Log before function execution
    print(f"[Function] Calling {context.function.name}")

    # Continue to next middleware or function execution
    await next(context)

    # Post-processing: Log after function execution
    print(f"[Function] {context.function.name} completed")
```

*Чат middleware'и*

Бул middleware агент менен LLM'ге жөнөтүлгөн сурамдардын ортосунда аракетти аткарууга же логго жазууга мүмкүндүк берет.

Ал AI кызматына жөнөтүлүп жаткан `messages` (билдирүүлөр) сыяктуу маанилүү маалыматты камтыйт.

```python
async def logging_chat_middleware(
    context: ChatContext,
    next: Callable[[ChatContext], Awaitable[None]],
) -> None:
    """Chat middleware that logs AI interactions."""
    # Pre-processing: Log before AI call
    print(f"[Chat] Sending {len(context.messages)} messages to AI")

    # Continue to next middleware or AI service
    await next(context)

    # Post-processing: Log after AI response
    print("[Chat] AI response received")

```

**Агенттин эс тутуму**

[Агенттин эс тутуму сабагында](../13-agent-memory/README.md) эс тутум эмне үчүн маанилүү экенин көрдүңүз: ал агентке сиз айткан нерселерди эстеп калууга мүмкүндүк берет, ошондуктан бир эле нерсени кайталап айтуунун кереги жок. Microsoft Agent Framework эс тутум үчүн үч курамдык бөлүктү берет жана ар бири мурункусуна таянат. Үчөө тең бир убакта керек эмес. Сессиялардан баштап, калгандарын агентиңизге керек болгондо кошуңуз.

*Сессиялар менен кыска мөөнөттүү эс тутум*

**Сессия** бир маектин тарыхын сактайт. Аны сиз сүйлөшүп жатканда агент жазып турган блокнот катары элестетиңиз. Сессиялар менен жогорудагы агенттин сессиялары бөлүмүндө тааныштыңыз:

```python
session = agent.create_session()
await agent.run("Hi, I'd like to plan a trip to Lisbon.", session=session)
```

Кошумча эч нерсе жөндөөнүн кереги жок. Agent Framework билдирүүлөрдү сессияда сиз үчүн сактайт. Ал үчүн `InMemoryHistoryProvider` деген ичине курулган **тарых провайдерин** (билдирүүлөрдү жүктөп, сактаган компонентти) колдонот. Бул блокнот программаңыз иштеп турганда гана сакталат.

*Маекти кийинчерээк улантуу үчүн сактоо*

Тиркемеңиз кайра иштетилгенден кийин маекти улантуу үчүн сессияны сактап, кайра жүктөңүз. `to_dict()` сессияны тарыхы менен кошо JSON катары сактоого боло турган жөнөкөй маалыматка айлантат:

```python
import json

from agent_framework import AgentSession

# Save the conversation, for example when the user closes the app.
with open("trip_session.json", "w", encoding="utf-8") as file:
    json.dump(session.to_dict(), file)

# Later, load it and carry on where you left off.
with open("trip_session.json", encoding="utf-8") as file:
    restored_session = AgentSession.from_dict(json.load(file))

response = await agent.run("Where am I going again?", session=restored_session)
print(response.text)
```

Калыбына келтирилген сессияда мурунку билдирүүлөр сакталып калгандыктан, агент "Lisbon" деп жооп бере алат. Чыныгы тиркеме адатта ар бир колдонуучунун сакталган сессиясын локалдык файлда эмес, маалымат базасында сактайт.

*Контекст провайдерлери менен узак мөөнөттүү эс тутум*

Кээде агент *ар башка* маектердин ортосунда бир фактыны, мисалы, саякатчынын жактырган ордун, эстеп калышы керек. Муну **контекст провайдери** (context provider) аткарат. Бул – Agent Framework ар бир иштетүүдө чакырган эки hook'у бар чакан класс:

• **`before_run`**: Модель чакырылганга чейин иштейт. Аны агент эстеши керек болгон нерсени кошуу үчүн колдонуңуз, мисалы, "Бул саякатчы терезе жагындагы орунду жактырат".

• **`after_run`**: Модель жооп бергенден кийин иштейт. Аны сактап коюуга арзырлык жаңы фактыларды байкоо үчүн колдонуңуз.

Каалоолордун бир түрүн эстеп калган чакан провайдер:

```python
from agent_framework import ContextProvider


class TravelPreferences(ContextProvider):
    """Remembers seat preferences the traveler mentions."""

    def __init__(self) -> None:
        super().__init__(source_id="travel_preferences")
        self.preferences: set[str] = set()

    async def before_run(self, *, agent, session, context, state) -> None:
        # Tell the model what we already know before it answers.
        if self.preferences:
            context.extend_instructions(
                self.source_id,
                "Traveler preferences: " + ", ".join(sorted(self.preferences)),
            )

    async def after_run(self, *, agent, session, context, state) -> None:
        # Remember a preference if the traveler just mentioned one.
        for message in context.input_messages:
            if "window seat" in message.text.lower():
                self.preferences.add("prefers a window seat")
```

Аны колдонуу үчүн провайдерди бул сабактын башында түзгөн ошол эле `client` менен `as_agent()`'ке бериңиз:

```python
agent = client.as_agent(
    name="TravelAgent",
    instructions="You are a friendly travel assistant.",
    context_providers=[TravelPreferences()],
)

await agent.run("I always book a window seat.", session=agent.create_session())

# A brand-new session has no shared history, but the provider still remembers.
response = await agent.run("Which seat should I choose?", session=agent.create_session())
print(response.text)
```

Экинчи иштетүү жаңы сессияны баштайт, ошондуктан ал биринчи маекти көрө албайт. Ошентсе да агент терезе жагындагы орунду сунуштайт, анткени `before_run` сакталган каалоону анын нускамаларына кошкон. Сессиялар да мурункудай эле иштей берет: өзүңүздүкүн бербесеңиз, Agent Framework ичине курулган тарых провайдерин автоматтык түрдө кошот.

Бул мисал бардык колдонуучулардын каалоолорун эс тутумда чогуу сактайт, үйрөнүү үчүн бул жетиштүү. Чыныгы тиркемеде аларды ар бир колдонуучу үчүн өзүнчө маалымат базасында сактайсыз. Даяр эс тутум кызматтары да ушундай эле туташтырылат. Мисалы, кошумча `agent-framework-mem0` пакети (жазылып жаткан учурда алдын ала чыгарылган версия) эс тутумдарды [Mem0](../13-agent-memory/README.md#mem0)'до сактаган `Mem0ContextProvider`'ди берет.

**Агенттин байкоосу**

Байкоо ишенимдүү жана кармап турууга оңой агенттик системаларды курууда маанилүү. MAF жакшыраак байкоо үчүн трассалоону жана өлчөгүчтөрдү берүү максатында OpenTelemetry менен интеграцияланат.

```python
from agent_framework.observability import get_tracer, get_meter

tracer = get_tracer()
meter = get_meter()
with tracer.start_as_current_span("my_custom_span"):
    # do something
    pass
counter = meter.create_counter("my_custom_counter")
counter.add(1, {"key": "value"})
```

### Иш агымдары (Workflows)

MAF тапшырманы аткаруу үчүн алдын ала аныкталган кадамдар болгон жана ошол кадамдарда AI агенттерди компонент катары камтыган иш агымдарын сунуштайт.

Иш агымдары башкаруу агымын жакшыртууга мүмкүндүк берген ар кандай компоненттерден турат. Иш агымдары ошондой эле **көп агенттүү оркестрацияны** жана иш агымынын абалын сактоо үчүн **текшерүү чекиттерин (checkpointing)** камсыз кылат.

Иш агымынын негизги компоненттери:

**Аткаруучулар (Executors)**

Аткаруучулар кирүүчү билдирүүлөрдү алып, дайындалган тапшырмаларын аткарып, андан кийин чыгуучу билдирүүнү түзөт. Бул иш агымын чоңураак тапшырманы аяктоого карай алга жылдырат. Аткаруучулар AI агент же атайын логика болушу мүмкүн.

**Кырлар (Edges)**

Кырлар иш агымындагы билдирүүлөрдүн агымын аныктоо үчүн колдонулат. Алар төмөнкүдөй болушу мүмкүн:

*Түз кырлар* – Аткаруучулардын ортосундагы жөнөкөй бирге-бир туташуулар:

```python
from agent_framework import WorkflowBuilder

builder = WorkflowBuilder()
builder.add_edge(source_executor, target_executor)
builder.set_start_executor(source_executor)
workflow = builder.build()
```

*Шарттуу кырлар* – Белгилүү бир шарт аткарылгандан кийин иштейт. Мисалы, мейманканада бош бөлмөлөр жок болгондо аткаруучу башка варианттарды сунуштай алат.

*Switch-case кырлары* – Аныкталган шарттарга жараша билдирүүлөрдү ар кандай аткаруучуларга багыттайт. Мисалы, саякатчы кардардын артыкчылыктуу кирүү укугу болсо, анын тапшырмалары башка иш агымы аркылуу аткарылат.

*Fan-out кырлары* – Бир билдирүүнү бир нече максатка жөнөтөт.

*Fan-in кырлары* – Ар кандай аткаруучулардан бир нече билдирүүнү чогултуп, бир максатка жөнөтөт.

**Окуялар (Events)**

Иш агымдарын жакшыраак байкоо үчүн MAF аткаруу үчүн ичине курулган окуяларды сунуштайт, анын ичинде:

- `WorkflowStartedEvent`  – Иш агымынын аткарылышы башталат
- `WorkflowOutputEvent` – Иш агымы натыйжа берет
- `WorkflowErrorEvent` – Иш агымы катага туш болот
- `ExecutorInvokeEvent`  – Аткаруучу иштетүүнү баштайт
- `ExecutorCompleteEvent`  – Аткаруучу иштетүүнү аяктайт
- `RequestInfoEvent` – Сурам берилет

## MAF'тын өнүккөн паттерндери

Жогорудагы бөлүмдөр Microsoft Agent Framework'тун негизги түшүнүктөрүн камтыйт. Татаалыраак агенттерди курган сайын эске алууга боло турган айрым өнүккөн паттерндер:

- **Middleware'ди айкалыштыруу**: Агенттин жүрүм-турумун так башкаруу үчүн функция жана чат middleware'ин колдонуп, бир нече middleware иштеткичтерин (логдоо, аутентификация, ылдамдыкты чектөө) чынжырга бириктириңиз.
- **Иш агымынын текшерүү чекиттери**: Узакка созулган агент процесстерин сактоо жана улантуу үчүн иш агымынын окуяларын жана сериялаштырууну колдонуңуз.
- **Куралдарды динамикалык тандоо**: Ар бир сурам үчүн тиешелүү куралдарды гана көрсөтүү үчүн куралдардын сүрөттөмөлөрү боюнча RAG'ды MAF'тын куралдарды каттоосу менен айкалыштырыңыз.
- **Көп агенттүү өткөрүп берүү**: Адистештирилген агенттердин ортосундагы өткөрүп берүүлөрдү оркестрациялоо үчүн иш агымынын кырларын жана шарттуу маршруттоону колдонуңуз.

## LangChain / LangGraph агенттерин Microsoft Foundry'де жайгаштыруу

Microsoft Agent Framework **башка фреймворктор менен шайкеш** – сиз MAF менен жазылган агенттер менен гана чектелбейсиз. Эгер сизде **LangChain** же **LangGraph** менен курулган агент бар болсо, аны **Microsoft Foundry'дин хостингдеги агенти** катары иштете аласыз. Ошондо агенттин логикасы LangGraph'та калып, Foundry сиз үчүн иштөө чөйрөсүн, сессияларды, масштабдоону, идентификацияны жана протокол эндпоинттерин башкарат.

Бул `langchain_azure_ai.agents.hosting` пакети аркылуу жасалат. Ал компиляцияланган LangGraph графын Foundry'дин хостингдеги агенттери колдонгон протоколдор аркылуу берет.

**1. Хостинг кошумчасын орнотуңуз:**

```bash
pip install -U "langchain-azure-ai[hosting]>=1.2.4" azure-identity
```

`hosting` кошумчасы Foundry протокол китепканаларын орнотот: `azure-ai-agentserver-responses` (OpenAI менен шайкеш `/responses` эндпоинти) жана `azure-ai-agentserver-invocations` (жалпы `/invocations` эндпоинти).

**2. Хостинг протоколун тандаңыз:**

| Протокол | Хост классы | Эндпоинт | Качан колдонуу керек |
|----------|-----------|----------|----------|
| **Responses** | `ResponsesHostServer` | `/responses` | OpenAI менен шайкеш чат, агымдык жооптор, жооптордун тарыхы жана маек thread'дери керек болсо – маектешүүчү агенттер үчүн сунушталган демейки вариант. |
| **Invocations** | `InvocationsHostServer` | `/invocations` | Атайын JSON формасы, webhook стилиндеги эндпоинт же маектешүүгө тиешеси жок иштетүү керек болсо. |

**Responses API Foundry'де агент стилиндеги иштеп чыгуунун негизги API'ы** болгондуктан, көпчүлүк агенттер үчүн `ResponsesHostServer`'ден баштаңыз.

**3. Чөйрө өзгөрмөлөрүн жөндөңүз** (`DefaultAzureCredential` аутентификациялана алышы үчүн адегенде `az login` аткарыңыз):

```bash
export FOUNDRY_PROJECT_ENDPOINT="https://<resource>.services.ai.azure.com/api/projects/<project>"
export FOUNDRY_MODEL_NAME="gpt-5-mini"
```

Агент кийин Foundry'де хостингдеги агент катары иштегенде, платформа `FOUNDRY_PROJECT_ENDPOINT`'ти автоматтык түрдө берет.

**4. LangGraph агентин Responses протоколу аркылуу бериңиз:**

```python
import os

from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential, get_bearer_token_provider
from langchain.agents import create_agent
from langchain_openai import ChatOpenAI
from langchain_azure_ai.agents.hosting import ResponsesHostServer

_AZURE_AI_SCOPE = "https://ai.azure.com/.default"


def build_chat_model() -> ChatOpenAI:
    project_endpoint = os.environ["FOUNDRY_PROJECT_ENDPOINT"].rstrip("/")
    deployment = os.environ.get("FOUNDRY_MODEL_NAME", "gpt-5-mini")
    credential = DefaultAzureCredential()
    project = AIProjectClient(endpoint=project_endpoint, credential=credential)
    openai_client = project.get_openai_client()
    token_provider = get_bearer_token_provider(credential, _AZURE_AI_SCOPE)

    # ChatOpenAI here targets the Foundry project's OpenAI-compatible (Responses) endpoint.
    return ChatOpenAI(
        model=deployment,
        base_url=str(openai_client.base_url),
        api_key=token_provider,
    )


def main() -> None:
    graph = create_agent(build_chat_model(), tools=[])
    port = int(os.environ.get("PORT", "8088"))
    ResponsesHostServer(graph).run(port=port)


if __name__ == "__main__":
    main()
```

Аны `python main.py` менен жергиликтүү иштетип, андан кийин `http://localhost:8088/responses` дарегине Responses сурамын жөнөтүңүз.

**Негизги жүрүм-турумдар:**

- **Маектер**: Кардарлар `previous_response_id` же `conversation` ID'син берүү менен маекти улантышат. Эгер графыңыз LangGraph checkpointer'и менен компиляцияланса, Foundry маектин абалын текшерүү чекитине байлайт (продакшнда туруктуу checkpointer колдонуңуз; `MemorySaver` жергиликтүү тестирлөө үчүн жарайт).
- **Human-in-the-loop**: Эгер графыңыз LangGraph'тын `interrupt()` функциясын колдонсо, `ResponsesHostServer` күтүлүп жаткан үзгүлтүктү Responses'тун `function_call` / `mcp_approval_request` элементи катары көрсөтөт, ал эми кардарлар тиешелүү `function_call_output` / `mcp_approval_response` менен улантышат.
- **Foundry'ге деплой кылуу**: Бул локалдык `ResponsesHostServer` мисалы өзүнчө Foundry деплойунун шаблону эмес. Чыныгы деплой үчүн учурдагы [хостингдеги агенттер боюнча тез баштоо колдонмосун](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent) аткарып, анын LangChain/LangGraph жолун тандаңыз жана колдоого алынып турган [Foundry хостингдеги агент мисалын](https://github.com/microsoft-foundry/foundry-samples/tree/main/samples/python/hosted-agents/agent-framework/responses/01-basic) колдонуңуз. Деплой **Foundry Project Manager** ролун жана долбоордун кошумча алдын ала талаптарын керектейт; ресурстарды түзүүдөн мурун шаблонду карап чыгыңыз.

Бул мисалдын локалдык түрдө иштей турган версиясы [code-samples/14-langchain-hosted-agent.py](../../../14-microsoft-agent-framework/code-samples/14-langchain-hosted-agent.py) файлында жайгашкан. LangGraph хостинги боюнча толук колдонмо, анын ичинде Invocations протоколу, атайын сурам схемалары жана көйгөйлөрдү чечүү үчүн [LangGraph агенттерин Foundry'дин хостингдеги агенттери катары жайгаштыруу](https://learn.microsoft.com/azure/foundry/how-to/develop/langchain-hosted-agents) барагын караңыз.

## Код мисалдары

Microsoft Agent Framework үчүн код мисалдарын бул репозиторийдеги `xx-python-agent-framework` жана `xx-dotnet-agent-framework` файлдарынан табасыз.

## Microsoft Agent Framework боюнча дагы суроолоруңуз барбы?

Башка окуучулар менен таанышуу, консультациялык сааттарга катышуу жана AI агенттер боюнча суроолоруңузга жооп алуу үчүн [Microsoft Foundry Discord](https://discord.com/invite/ATgtXmAS5D) серверине кошулуңуз.
## Мурунку сабак

[AI агенттер үчүн эс тутум](../13-agent-memory/README.md)

## Кийинки сабак

[Компьютерди башкарган агенттерди (CUA) түзүү](../15-browser-use/README.md)

---

**Эскертүү:** Бул документ AI жардамы менен которулду. Тактыкка аракет кылганыбызга карабастан, котормодо каталар же так эместиктер кездешиши мүмкүн. Негизги булак катары англис тилиндеги түп нуска эсептелет.

[![Жакшы AI агенттерди кантип долбоорлоо керек](../../../04-tool-use/images/lesson-4-thumbnail.png)](https://youtu.be/vieRiPRx-gI?si=cEZ8ApnT6Sus9rhn)

> _(Бул сабактын видеосун көрүү үчүн жогорудагы сүрөттү басыңыз)_

# Куралдарды колдонуу паттерни

Куралдар кызыктуу, анткени алар AI агенттерге кеңирээк мүмкүнчүлүктөрдү берет. Агенттин аткара турган аракеттеринин тизмеси чектелүү болбостон, курал кошуу менен ал эми аракеттердин кеңири чөйрөсүн аткара алат. Бул бөлүмдө AI агенттер өз максаттарына жетүү үчүн белгилүү куралдарды кантип колдоно аларын сүрөттөгөн Куралдарды колдонуу паттернин карайбыз.

## Киришүү

Бул сабакта төмөнкү суроолорго жооп издейбиз:

- Куралдарды колдонуу паттерни деген эмне?
- Аны кандай учурларда колдонсо болот?
- Бул паттерн ишке ашыруу үчүн кандай элементтер/курамдык бөлүктөр керек?
- Ишенимдүү AI агенттерди түзүү үчүн Куралдарды колдонуу паттернин колдонууда эмнелерге өзгөчө көңүл буруу керек?

## Окуу максаттары

Бул сабакты аяктагандан кийин сиз:

- Куралдарды колдонуу паттернин жана анын максатын аныктай аласыз.
- Куралдарды колдонуу паттерни колдонула турган учурларды аныктай аласыз.
- Бул паттерн ишке ашыруу үчүн керектүү негизги элементтерди түшүнөсүз.
- Бул паттерн колдонгон AI агенттердин ишенимдүүлүгүн камсыз кылуу үчүн эмнелерди эске алуу керектигин билесиз.

## Куралдарды колдонуу паттерни деген эмне?

**Куралдарды колдонуу паттерни** LLM'дерге белгилүү максаттарга жетүү үчүн тышкы куралдар менен өз ара аракеттенүү мүмкүнчүлүгүн берүүгө багытталган. Куралдар – агент аракеттерди аткаруу үчүн иштете турган код. Курал калькулятор сыяктуу жөнөкөй функция же акциялардын баасын же аба ырайынын болжолун текшерүү сыяктуу үчүнчү тараптын кызматына API чакыруу болушу мүмкүн. AI агенттердин контекстинде куралдар агенттер тарабынан **модель түзгөн функция чакырууларына** жооп катары аткарылуу үчүн иштелип чыккан.

## Аны кандай учурларда колдонсо болот?

AI агенттер куралдарды татаал тапшырмаларды аткаруу, маалымат алуу же чечим кабыл алуу үчүн колдоно алышат. Куралдарды колдонуу паттерни көбүнчө маалымат базалары, веб-кызматтар же код интерпретаторлору сыяктуу тышкы системалар менен динамикалык өз ара аракеттенүүнү талап кылган сценарийлерде колдонулат. Бул мүмкүнчүлүк бир катар ар кандай учурларда пайдалуу:

- **Маалыматты динамикалык түрдө алуу:** Агенттер акыркы маалыматты алуу үчүн тышкы API'ларга же маалымат базаларына сурам жөнөтө алышат (мисалы, маалыматты талдоо үчүн SQLite маалымат базасына сурам жөнөтүү, акциялардын баасын же аба ырайы тууралуу маалыматты алуу).
- **Кодду аткаруу жана интерпретациялоо:** Агенттер математикалык маселелерди чечүү, отчетторду түзүү же симуляцияларды жүргүзүү үчүн кодду же скрипттерди аткара алышат.
- **Иш агымдарын автоматташтыруу:** Тапшырмаларды пландоочулар, электрондук почта кызматтары же маалымат түтүктөрү (data pipelines) сыяктуу куралдарды интеграциялоо аркылуу кайталануучу же көп кадамдуу иш агымдарын автоматташтыруу.
- **Кардарларды колдоо:** Агенттер колдонуучулардын суроолорун чечүү үчүн CRM системалары, тикет платформалары же билим базалары менен иштей алышат.
- **Мазмун түзүү жана оңдоо:** Агенттер мазмун түзүү тапшырмаларына жардам берүү үчүн грамматиканы текшерүүчүлөр, текстти кыскартуучулар же мазмундун коопсуздугун баалоочулар сыяктуу куралдарды колдоно алышат.

## Куралдарды колдонуу паттернин ишке ашыруу үчүн кандай элементтер/курамдык бөлүктөр керек?

Бул курамдык бөлүктөр AI агентке тапшырмалардын кеңири чөйрөсүн аткарууга мүмкүндүк берет. Куралдарды колдонуу паттернин ишке ашыруу үчүн керектүү негизги элементтерди карап көрөлү:

- **Функция/курал схемалары**: Жеткиликтүү куралдардын толук аныктамалары, анын ичинде функциянын аты, максаты, талап кылынган параметрлери жана күтүлгөн натыйжалары. Бул схемалар LLM'ге кандай куралдар бар экенин жана туура сурамдарды кантип түзүү керектигин түшүнүүгө мүмкүндүк берет.

- **Функцияларды аткаруу логикасы**: Колдонуучунун ниетине жана маектин контекстине жараша куралдар кантип жана качан чакырыларын башкарат. Бул куралдарды колдонууну динамикалык түрдө аныктаган пландоочу модулдарды, маршруттоо механизмдерин же шарттуу агымдарды камтышы мүмкүн.

- **Билдирүүлөрдү иштетүү системасы**: Колдонуучунун киргизүүлөрү, LLM'дин жооптору, курал чакыруулары жана куралдардын натыйжалары ортосундагы маек агымын башкарган компоненттер.

- **Куралдарды интеграциялоо фреймворку**: Агентти жөнөкөй функциялар болобу же татаал тышкы кызматтар болобу, ар кандай куралдар менен байланыштырган инфраструктура.

- **Каталарды иштетүү жана текшерүү**: Куралдарды аткаруудагы иштен чыгууларды иштетүү, параметрлерди текшерүү жана күтүлбөгөн жоопторду башкаруу механизмдери.

- **Абалды башкаруу**: Көп айлампалуу өз ара аракеттенүүлөрдө ырааттуулукту камсыз кылуу үчүн маектин контекстин, мурунку курал чакырууларын жана туруктуу маалыматтарды көзөмөлдөйт.

Эми функция/курал чакырууну кененирээк карап көрөлү.

### Функция/курал чакыруу

Функция чакыруу (function calling) – чоң тил моделдерине (LLM) куралдар менен өз ара аракеттенүүгө мүмкүндүк берүүнүн негизги жолу. "Функция" жана "курал" сөздөрү көп учурда бири-биринин ордуна колдонулат, анткени "функциялар" (кайра колдонулуучу код блоктору) агенттер тапшырмаларды аткаруу үчүн колдонгон "куралдар" болуп саналат. Функциянын кодун чакыруу үчүн LLM колдонуучунун суранычын функциялардын сүрөттөмөсү менен салыштырышы керек. Бул үчүн LLM'ге бардык жеткиликтүү функциялардын сүрөттөмөлөрүн камтыган схема жөнөтүлөт. Андан кийин LLM тапшырмага эң ылайыктуу функцияны тандап, анын атын жана аргументтерин кайтарат. Тандалган функция чакырылып, анын жообу кайра LLM'ге жөнөтүлөт, ал эми LLM бул маалыматты колдонуучунун суранычына жооп берүү үчүн колдонот.

Иштеп чыгуучулар агенттер үчүн функция чакырууну ишке ашыруусу үчүн төмөнкүлөр керек:

1. Функция чакырууну колдогон LLM модели
2. Функциялардын сүрөттөмөлөрүн камтыган схема
3. Сүрөттөлгөн ар бир функциянын коду

Муну шаардагы учурдагы убакытты алуу мисалында көрсөтөлү:

1. **Функция чакырууну колдогон LLM'ди инициализациялоо:**

    Бардык эле моделдер функция чакырууну колдой бербейт, ошондуктан сиз колдонуп жаткан LLM аны колдой турганын текшерүү маанилүү. <a href="https://learn.microsoft.com/azure/ai-services/openai/how-to/function-calling" target="_blank">Azure OpenAI</a> функция чакырууну колдойт. Azure OpenAI **Responses API**'га (туруктуу `/openai/v1/` эндпоинти, `api_version` керек эмес) OpenAI клиентин инициализациялоодон баштасак болот.

    ```python
    # Initialize the OpenAI client for Azure OpenAI (Responses API, v1 endpoint)
    client = OpenAI(
        base_url=f"{os.environ['AZURE_OPENAI_ENDPOINT'].rstrip('/')}/openai/v1/",
        api_key=os.environ["AZURE_OPENAI_API_KEY"],
    )
    deployment_name = os.environ["AZURE_OPENAI_DEPLOYMENT"]
    ```

1. **Функциянын схемасын түзүү**:

    Андан кийин функциянын атын, функция эмне кыларынын сүрөттөмөсүн жана функциянын параметрлеринин аттары менен сүрөттөмөлөрүн камтыган JSON схемасын аныктайбыз.
    Андан соң бул схеманы Сан-Францискодогу убакытты табуу боюнча колдонуучунун суранычы менен бирге мурда түзүлгөн клиентке беребиз. Белгилей кетчү маанилүү нерсе: суроого акыркы жооп **эмес**, **курал чакыруусу** кайтарылат. Жогоруда айтылгандай, LLM тапшырма үчүн тандаган функциянын атын жана ага берилүүчү аргументтерди кайтарат.

    ```python
    # Function description for the model to read (Responses API flat tool format)
    tools = [
        {
            "type": "function",
            "name": "get_current_time",
            "description": "Get the current time in a given location",
            "parameters": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "The city name, e.g. San Francisco",
                    },
                },
                "required": ["location"],
            },
        }
    ]
    ```
   
    ```python
  
    # Initial user message
    messages = [{"role": "user", "content": "What's the current time in San Francisco"}]

    # First API call: Ask the model to use the function
    response = client.responses.create(
        model=deployment_name,
        input=messages,
        tools=tools,
        tool_choice="auto",
        store=False,
    )

    # The Responses API returns tool calls as function_call items in response.output.
    # Append them to the conversation so the model has full context on the next turn.
    messages += response.output

    print("Model's response:")
    print(response.output)
  
    ```

    ```bash
    Model's response:
    [ResponseFunctionToolCall(arguments='{"location":"San Francisco"}', call_id='call_pOsKdUlqvdyttYB67MOj434b', name='get_current_time', type='function_call')]
    ```
  
1. **Тапшырманы аткаруу үчүн керектүү функциянын коду:**

    LLM кайсы функцияны иштетүү керектигин тандагандан кийин, тапшырманы аткарган кодду жазып, аткаруу керек.
    Учурдагы убакытты алуу кодун Python'до жаза алабыз. Ошондой эле акыркы натыйжаны алуу үчүн response_message'тен аты менен аргументтерди алган кодду жазышыбыз керек.

    ```python
      def get_current_time(location):
        """Get the current time for a given location"""
        print(f"get_current_time called with location: {location}")  
        location_lower = location.lower()
        
        for key, timezone in TIMEZONE_DATA.items():
            if key in location_lower:
                print(f"Timezone found for {key}")  
                current_time = datetime.now(ZoneInfo(timezone)).strftime("%I:%M %p")
                return json.dumps({
                    "location": location,
                    "current_time": current_time
                })
      
        print(f"No timezone data found for {location_lower}")  
        return json.dumps({"location": location, "current_time": "unknown"})
    ```

     ```python
    # Handle function calls
    tool_calls = [item for item in response.output if item.type == "function_call"]
    if tool_calls:
        for tool_call in tool_calls:
            if tool_call.name == "get_current_time":

                function_args = json.loads(tool_call.arguments)

                time_response = get_current_time(
                    location=function_args.get("location")
                )

                # Return the tool result as a function_call_output item
                messages.append({
                    "type": "function_call_output",
                    "call_id": tool_call.call_id,
                    "output": time_response,
                })
    else:
        print("No tool calls were made by the model.")

    # Second API call: Get the final response from the model
    final_response = client.responses.create(
        model=deployment_name,
        input=messages,
        tools=tools,
        store=False,
    )

    return final_response.output_text
     ```

     ```bash
      get_current_time called with location: San Francisco
      Timezone found for san francisco
      The current time in San Francisco is 09:24 AM.
     ```

Функция чакыруу агенттин куралдарды колдонуу долбоорунун көпчүлүгүнүн, балким баарынын, өзөгүндө турат, бирок аны нөлдөн баштап ишке ашыруу кээде кыйын болушу мүмкүн.
[2-сабакта](../02-explore-agentic-frameworks/README.md) үйрөнгөнүбүздөй, агенттик фреймворктор куралдарды колдонууну ишке ашыруу үчүн даяр курамдык бөлүктөрдү берет.

## Агенттик фреймворктор менен куралдарды колдонуунун мисалдары

Ар кандай агенттик фреймворкторду колдонуп, Куралдарды колдонуу паттернин кантип ишке ашырса болорунун мисалдары:

### Microsoft Agent Framework

<a href="https://learn.microsoft.com/azure/ai-services/agents/overview" target="_blank">Microsoft Agent Framework</a> – AI агенттерди түзүү үчүн ачык булактуу AI фреймворку. Ал куралдарды `@tool` декоратору бар Python функциялары катары аныктоого мүмкүндүк берип, функция чакырууну колдонуу процессин жөнөкөйлөтөт. Фреймворк модель менен кодуңуздун ортосундагы алмашууну өзү башкарат. Ошондой эле ал `FoundryChatClient` аркылуу File Search жана Code Interpreter сыяктуу даяр куралдарга жетүүнү камсыз кылат.

Төмөнкү диаграмма Microsoft Agent Framework менен функция чакыруу процессин көрсөтөт:

![функция чакыруу](../../../04-tool-use/images/functioncalling-diagram.png)

Microsoft Agent Framework'та куралдар декоратор менен белгиленген функциялар катары аныкталат. Мурда көргөн `get_current_time` функциясын `@tool` декораторун колдонуп куралга айландыра алабыз. Фреймворк функцияны жана анын параметрлерин автоматтык түрдө сериялаштырып, LLM'ге жөнөтүлүүчү схеманы түзөт.

```python
import os
from agent_framework import tool
from agent_framework.foundry import FoundryChatClient
from azure.identity import AzureCliCredential

@tool(approval_mode="never_require")
def get_current_time(location: str) -> str:
    """Get the current time for a given location"""
    ...

# Create the client
provider = FoundryChatClient(
    project_endpoint=os.environ["AZURE_AI_PROJECT_ENDPOINT"],
    model=os.environ["AZURE_AI_MODEL_DEPLOYMENT_NAME"],
    credential=AzureCliCredential(),
)

# Create an agent and run with the tool
agent = provider.as_agent(name="TimeAgent", instructions="Use available tools to answer questions.", tools=get_current_time)
response = await agent.run("What time is it?")
```

#### MCP серверинен келген куралдар

Куралдар сөзсүз эле өзүңүздүн кодуңуздагы функциялар болушу шарт эмес. Model Context Protocol'ду (MCP, [11-сабакта](../11-agentic-protocols/README.md) каралат) колдогон сервер өз куралдарын алардын схемалары менен бирге жарыялайт, ал эми фреймворк аларды декоратор менен белгиленген функцияны сериялаштыргандай эле жүктөй алат. `MCPStreamableHTTPTool` ушундай серверге HTTP аркылуу туташып, куралдардын схемаларын окуйт жана аларды моделге жергиликтүү куралдар менен катар сунуштайт.

Төмөнкү мисалда <a href="https://keenable.ai" target="_blank">Keenable</a> жайгаштырган веб-издөө сервери колдонулат. Аны аккаунтсуз жана API ачкычысыз акысыз колдонсо болот (сурамдар ар бир IP үчүн чектелген), ошондуктан сизге моделиңиз үчүн гана кирүү маалыматтары керек. Каалаган алыскы курал сыяктуу эле, модель жазган сурамдар ошол серверге жөнөтүлөт.

```python
from agent_framework import MCPStreamableHTTPTool

web_search = MCPStreamableHTTPTool(
    name="Keenable web search",
    url="https://api.keenable.ai/mcp",
)

# Connecting loads the server's tool schemas; the agent decides when to call them
async with web_search:
    agent = provider.as_agent(
        name="ResearchAgent",
        instructions="Use available tools to answer questions.",
        tools=[web_search],
    )
    response = await agent.run("What is new in the latest Python release?")
    print(response.text)
```

Сервер эки куралды жарыялайт: `search_web_pages` жана `fetch_page_content`. Суроо үчүн акыркы маалымат керек болгондо модель `search_web_pages` куралын чакырып, аталыштарды, URL'дерди жана тексттин үзүндүлөрүн алат да, жообун ошолордун негизинде жазат. Бул жогорудагы `get_current_time` мисалындагы эле цикл.

### Microsoft Foundry Agent Service

<a href="https://learn.microsoft.com/azure/ai-services/agents/overview" target="_blank">Microsoft Foundry Agent Service</a> – иштеп чыгуучуларга негизги эсептөө жана сактоо ресурстарын башкаруунун кереги жок эле жогорку сапаттагы, кеңейтилүүчү AI агенттерди коопсуз түзүүгө, деплой кылууга жана масштабдоого мүмкүндүк берүү үчүн иштелип чыккан жаңыраак агенттик фреймворк. Ал ишкана деңгээлиндеги коопсуздугу бар толугу менен башкарылуучу кызмат болгондуктан, айрыкча ишкана тиркемелери үчүн пайдалуу.

LLM API'ы менен түз иштеп чыгууга салыштырганда Microsoft Foundry Agent Service айрым артыкчылыктарды берет:

- Автоматтык курал чакыруу – курал чакыруусун талдап, куралды чакырып, жоопту иштетүүнүн кереги жок; мунун баары эми сервер тарабында аткарылат
- Коопсуз башкарылган маалымат – маектин абалын өзүңүз башкаргандын ордуна, керектүү бардык маалыматты сактоо үчүн thread'дерге таяна аласыз
- Даяр куралдар – Bing, Azure AI Search жана Azure Functions сыяктуу маалымат булактарыңыз менен иштөө үчүн колдоно турган куралдар.

Microsoft Foundry Agent Service'теги жеткиликтүү куралдарды эки категорияга бөлсө болот:

1. Билим куралдары:
    - <a href="https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/bing-grounding?tabs=python&pivots=overview" target="_blank">Bing Search менен негиздөө (Grounding)</a>
    - <a href="https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/file-search?tabs=python&pivots=overview" target="_blank">File Search</a>
    - <a href="https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/azure-ai-search?tabs=azurecli%2Cpython&pivots=overview-azure-ai-search" target="_blank">Azure AI Search</a>

2. Аракет куралдары:
    - <a href="https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/function-calling?tabs=python&pivots=overview" target="_blank">Функция чакыруу</a>
    - <a href="https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/code-interpreter?tabs=python&pivots=overview" target="_blank">Code Interpreter</a>
    - <a href="https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/openapi-spec?tabs=python&pivots=overview" target="_blank">OpenAPI менен аныкталган куралдар</a>
    - <a href="https://learn.microsoft.com/azure/ai-services/agents/how-to/tools/azure-functions?pivots=overview" target="_blank">Azure Functions</a>

Agent Service бул куралдарды `toolset` катары бирге колдонууга мүмкүндүк берет. Ошондой эле ал белгилүү бир маектин билдирүүлөрүнүн тарыхын сактаган `threads`'ти колдонот.

Сиз Contoso деген компаниянын сатуу боюнча агентисиз дейли. Сатуу маалыматтарыңыз тууралуу суроолорго жооп бере алган маектешүүчү агентти иштеп чыккыңыз келет.

Төмөнкү сүрөт сатуу маалыматтарыңызды талдоо үчүн Microsoft Foundry Agent Service'ти кантип колдонсо болорун көрсөтөт:

![Агенттик кызмат иш жүзүндө](../../../04-tool-use/images/agent-service-in-action.jpg)

Бул куралдардын каалаганын кызмат менен колдонуу үчүн клиент түзүп, куралды же куралдар топтомун аныктай алабыз. Муну иш жүзүндө ишке ашыруу үчүн төмөнкү Python кодун колдонсок болот. LLM куралдар топтомун карап, колдонуучунун суранычына жараша колдонуучу түзгөн `fetch_sales_data_using_sqlite_query` функциясын же даяр Code Interpreter'ди колдонууну чече алат.

```python 
import os
from azure.ai.projects import AIProjectClient
from azure.identity import DefaultAzureCredential
from fetch_sales_data_functions import fetch_sales_data_using_sqlite_query # fetch_sales_data_using_sqlite_query function which can be found in a fetch_sales_data_functions.py file.
from azure.ai.projects.models import ToolSet, FunctionTool, CodeInterpreterTool

project_client = AIProjectClient.from_connection_string(
    credential=DefaultAzureCredential(),
    conn_str=os.environ["PROJECT_CONNECTION_STRING"],
)

# Initialize toolset
toolset = ToolSet()

# Initialize function calling agent with the fetch_sales_data_using_sqlite_query function and adding it to the toolset
fetch_data_function = FunctionTool(fetch_sales_data_using_sqlite_query)
toolset.add(fetch_data_function)

# Initialize Code Interpreter tool and adding it to the toolset. 
code_interpreter = CodeInterpreterTool()
toolset.add(code_interpreter)

agent = project_client.agents.create_agent(
    model="gpt-5-mini", name="my-agent", instructions="You are helpful agent", 
    toolset=toolset
)
```

## Ишенимдүү AI агенттерди түзүү үчүн Куралдарды колдонуу паттернин колдонууда эмнелерге өзгөчө көңүл буруу керек?

LLM'дер динамикалык түрдө түзгөн SQL'ге байланыштуу кеңири таралган тынчсыздануу – бул коопсуздук, айрыкча SQL инъекциясынын же маалымат базасын өчүрүү же бузуу сыяктуу зыяндуу аракеттердин коркунучу. Бул тынчсыздануулар негиздүү болгону менен, маалымат базасына кирүү уруксаттарын туура жөндөө менен аларды натыйжалуу азайтса болот. Көпчүлүк маалымат базалары үчүн бул базаны "окуу үчүн гана" режиминде жөндөөнү билдирет. PostgreSQL же Azure SQL сыяктуу маалымат базасы кызматтары үчүн тиркемеге "окуу үчүн гана" (SELECT) ролу дайындалышы керек.

Тиркемени коопсуз чөйрөдө иштетүү коргоону дагы күчөтөт. Ишкана сценарийлеринде маалыматтар адатта операциялык системалардан алынып, өзгөртүлүп, колдонуучуга ыңгайлуу схемасы бар "окуу үчүн гана" маалымат базасына же маалымат кампасына (data warehouse) жүктөлөт. Бул ыкма маалыматтардын коопсуз болушун, натыйжалуулук жана жеткиликтүүлүк үчүн оптималдаштырылышын жана тиркеменин чектелген, "окуу үчүн гана" кирүү укугуна ээ болушун камсыз кылат.

## Код мисалдары

- Python: [Agent Framework](../../../04-tool-use/code_samples/04-python-agent-framework.ipynb)
- .NET: [Agent Framework](../../../04-tool-use/code_samples/04-dotnet-agent-framework.md)

## Куралдарды колдонуу паттерндери боюнча дагы суроолоруңуз барбы?

Башка окуучулар менен таанышуу, консультациялык сааттарга катышуу жана AI агенттер боюнча суроолоруңузга жооп алуу үчүн [Microsoft Foundry Discord](https://discord.com/invite/ATgtXmAS5D) серверине кошулуңуз.

## Кошумча булактар

- <a href="https://microsoft.github.io/build-your-first-agent-with-azure-ai-agent-service-workshop/" target="_blank">Azure AI Agents Service воркшобу</a>
- <a href="https://github.com/Azure-Samples/contoso-creative-writer/tree/main/docs/workshop" target="_blank">Contoso Creative Writer көп агенттүү воркшобу</a>
- <a href="https://learn.microsoft.com/azure/ai-services/agents/overview" target="_blank">Microsoft Agent Framework боюнча сереп</a>

## Бул агентти смоук тест менен текшерүү (милдеттүү эмес)

[16-сабакта](../16-deploying-scalable-agents/README.md) агенттерди деплой кылууну үйрөнгөндөн кийин, бул сабактагы `TravelToolAgent` агентин (ал дагы эле куралдарын чакырып, жооп береби?) [`tests/lesson-04-smoke-tests.json`](../../../tests/lesson-04-smoke-tests.json) аркылуу смоук тест менен текшере аласыз. Аны кантип иштетүү керектигин [`tests/README.md`](../../../tests/README.md) файлынан караңыз.

## Мурунку сабак

[Агенттик паттерндерди түшүнүү](../03-agentic-design-patterns/README.md)

## Кийинки сабак

[Агенттик RAG](../05-agentic-rag/README.md)

---

**Эскертүү:** Бул документ AI жардамы менен которулду. Тактыкка аракет кылганыбызга карабастан, котормодо каталар же так эместиктер кездешиши мүмкүн. Негизги булак катары англис тилиндеги түп нуска эсептелет.

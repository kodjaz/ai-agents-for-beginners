[![Пландоо паттерни](../../../07-planning-design/images/lesson-7-thumbnail.png)](https://youtu.be/kPfJ2BrBCMY?si=9pYpPXp0sSbK91Dr)

> _(Бул сабактын видеосун көрүү үчүн жогорудагы сүрөттү басыңыз)_

# Пландоо паттерни

## Киришүү

Бул сабакта:

* Так жалпы максатты аныктоо жана татаал тапшырманы башкарылуучу тапшырмаларга бөлүү.
* Ишенимдүүрөөк жана машина окуй ала турган жооптор үчүн структураланган натыйжаны колдонуу.
* Динамикалык тапшырмаларды жана күтүлбөгөн киргизүүлөрдү иштетүү үчүн окуяга негизделген ыкманы колдонуу.

## Окуу максаттары

Бул сабакты аяктагандан кийин сиз төмөнкүлөрдү түшүнөсүз:

* AI агент эмнеге жетиши керектигин так билиши үчүн ага жалпы максатты аныктап, коюу.
* Татаал тапшырманы башкарылуучу кошумча тапшырмаларга бөлүп, аларды логикалык ырааттуулукка келтирүү.
* Агенттерди туура куралдар (мисалы, издөө куралдары же маалыматты талдоо куралдары) менен камсыз кылуу, аларды качан жана кантип колдонууну чечүү жана пайда болгон күтүлбөгөн кырдаалдарды иштетүү.
* Кошумча тапшырмалардын натыйжаларын баалап, натыйжалуулукту өлчөп, акыркы натыйжаны жакшыртуу үчүн аракеттерди кайталап оңдоо.

## Жалпы максатты аныктоо жана тапшырманы бөлүү

![Максаттарды жана тапшырмаларды аныктоо](../../../07-planning-design/images/defining-goals-tasks.png)

Реалдуу дүйнөдөгү тапшырмалардын көбү бир кадамда чечүү үчүн өтө татаал. AI агенттин пландоосун жана аракеттерин жетектөө үчүн ага кыска, так максат керек. Мисалы, төмөнкү максатты карап көрөлү:

    "Generate a 3-day travel itinerary."

("3 күндүк саякат маршрутун түз.")

Аны айтуу жөнөкөй болгону менен, дагы деле тактоону талап кылат. Максат канчалык так болсо, агент (жана ага кошулган адамдар) туура натыйжага, мисалы учуу варианттары, мейманкана сунуштары жана иш-чара сунуштары бар толук маршрутту түзүүгө ошончолук жакшы көңүл бура алат.

### Тапшырманы бөлүү

Чоң же чиеленишкен тапшырмалар кичинекей, максатка багытталган кошумча тапшырмаларга бөлүнгөндө башкарууга оңой болуп калат.
Саякат маршрутунун мисалында максатты төмөнкүлөргө бөлсөңүз болот:

* Учакка билет брондоо
* Мейманкана брондоо
* Унаа ижарасы
* Жекелештирүү

Андан кийин ар бир кошумча тапшырманы атайын агенттер же процесстер аткара алат. Бир агент эң арзан учак билеттерин издөөгө адистешсе, экинчиси мейманкана брондоого көңүл бурат ж.б. Андан соң координациялоочу же "төмөнкү агымдагы" агент бул натыйжаларды акыркы колдонуучу үчүн бир бирдиктүү маршрутка чогулта алат.

Бул модулдук ыкма акырындык менен жакшыртууга да мүмкүндүк берет. Мисалы, Тамак-аш сунуштары же Жергиликтүү иш-чаралар сунуштары үчүн адистештирилген агенттерди кошуп, маршрутту убакыттын өтүшү менен тактап турсаңыз болот.

### Структураланган натыйжа

Чоң тил моделдери (LLM) төмөнкү агымдагы агенттер же кызматтар үчүн талдоого жана иштетүүгө жеңилирээк болгон структураланган натыйжаны (мисалы, JSON) түзө алат. Бул айрыкча көп агенттүү контекстте пайдалуу, анда пландоонун натыйжасы алынгандан кийин бул тапшырмаларды аткарууга киришсек болот.

Төмөнкү Python үзүндүсү максатты кошумча тапшырмаларга бөлүп, структураланган планды түзгөн жөнөкөй пландоочу агентти көрсөтөт:

```python
from pydantic import BaseModel
from enum import Enum
from typing import List, Optional, Union
import json
import os
from typing import Optional
from pprint import pprint
from agent_framework.foundry import FoundryChatClient
from azure.identity import AzureCliCredential

class AgentEnum(str, Enum):
    FlightBooking = "flight_booking"
    HotelBooking = "hotel_booking"
    CarRental = "car_rental"
    ActivitiesBooking = "activities_booking"
    DestinationInfo = "destination_info"
    DefaultAgent = "default_agent"
    GroupChatManager = "group_chat_manager"

# Travel SubTask Model
class TravelSubTask(BaseModel):
    task_details: str
    assigned_agent: AgentEnum  # we want to assign the task to the agent

class TravelPlan(BaseModel):
    main_task: str
    subtasks: List[TravelSubTask]
    is_greeting: bool

provider = FoundryChatClient(
    project_endpoint=os.environ["AZURE_AI_PROJECT_ENDPOINT"],
    model=os.environ["AZURE_AI_MODEL_DEPLOYMENT_NAME"],
    credential=AzureCliCredential(),
)

# Define the user message
system_prompt = """You are a planner agent.
    Your job is to decide which agents to run based on the user's request.
    Provide your response in JSON format with the following structure:
{'main_task': 'Plan a family trip from Singapore to Melbourne.',
 'subtasks': [{'assigned_agent': 'flight_booking',
               'task_details': 'Book round-trip flights from Singapore to '
                               'Melbourne.'}
    Below are the available agents specialised in different tasks:
    - FlightBooking: For booking flights and providing flight information
    - HotelBooking: For booking hotels and providing hotel information
    - CarRental: For booking cars and providing car rental information
    - ActivitiesBooking: For booking activities and providing activity information
    - DestinationInfo: For providing information about destinations
    - DefaultAgent: For handling general requests"""

user_message = "Create a travel plan for a family of 2 kids from Singapore to Melbourne"

response = client.create_response(input=user_message, instructions=system_prompt)

response_content = response.output_text
pprint(json.loads(response_content))
```

### Көп агенттүү оркестрациясы бар пландоочу агент

Бул мисалда Семантикалык маршрутизатор агенти колдонуучунун суранычын алат (мисалы, "Саякатым үчүн мейманкана планы керек.").

Андан кийин пландоочу:

* Мейманкана планын алат: Пландоочу колдонуучунун билдирүүсүн алып, системалык промптко (анын ичинде жеткиликтүү агенттер тууралуу маалыматка) таянып, структураланган саякат планын түзөт.
* Агенттерди жана алардын куралдарын тизмелейт: Агенттердин реестри агенттердин тизмесин (мисалы, учак, мейманкана, унаа ижарасы жана иш-чаралар үчүн) алар сунуштаган функциялар же куралдар менен бирге сактайт.
* Планды тиешелүү агенттерге багыттайт: Кошумча тапшырмалардын санына жараша пландоочу билдирүүнү түз атайын агентке жөнөтөт (бир тапшырмалуу сценарийлер үчүн) же көп агенттүү кызматташуу үчүн топтук чаттын менеджери аркылуу координациялайт.
* Натыйжаны жыйынтыктайт: Акырында пландоочу түшүнүктүү болушу үчүн түзүлгөн планды кыскача жыйынтыктайт.
Төмөнкү Python код мисалы бул кадамдарды көрсөтөт:

```python

from pydantic import BaseModel

from enum import Enum
from typing import List, Optional, Union

class AgentEnum(str, Enum):
    FlightBooking = "flight_booking"
    HotelBooking = "hotel_booking"
    CarRental = "car_rental"
    ActivitiesBooking = "activities_booking"
    DestinationInfo = "destination_info"
    DefaultAgent = "default_agent"
    GroupChatManager = "group_chat_manager"

# Travel SubTask Model

class TravelSubTask(BaseModel):
    task_details: str
    assigned_agent: AgentEnum # we want to assign the task to the agent

class TravelPlan(BaseModel):
    main_task: str
    subtasks: List[TravelSubTask]
    is_greeting: bool
import json
import os
from typing import Optional

from agent_framework.foundry import FoundryChatClient
from azure.identity import AzureCliCredential

# Create the client

provider = FoundryChatClient(
    project_endpoint=os.environ["AZURE_AI_PROJECT_ENDPOINT"],
    model=os.environ["AZURE_AI_MODEL_DEPLOYMENT_NAME"],
    credential=AzureCliCredential(),
)

from pprint import pprint

# Define the user message

system_prompt = """You are a planner agent.
    Your job is to decide which agents to run based on the user's request.
    Below are the available agents specialized in different tasks:
    - FlightBooking: For booking flights and providing flight information
    - HotelBooking: For booking hotels and providing hotel information
    - CarRental: For booking cars and providing car rental information
    - ActivitiesBooking: For booking activities and providing activity information
    - DestinationInfo: For providing information about destinations
    - DefaultAgent: For handling general requests"""

user_message = "Create a travel plan for a family of 2 kids from Singapore to Melbourne"

response = client.create_response(input=user_message, instructions=system_prompt)

response_content = response.output_text

# Print the response content after loading it as JSON

pprint(json.loads(response_content))
```

Төмөндө мурунку коддун натыйжасы берилген. Андан кийин бул структураланган натыйжаны `assigned_agent`'ке багыттоо жана акыркы колдонуучуга саякат планын жыйынтыктап берүү үчүн колдонсоңуз болот.

```json
{
    "is_greeting": "False",
    "main_task": "Plan a family trip from Singapore to Melbourne.",
    "subtasks": [
        {
            "assigned_agent": "flight_booking",
            "task_details": "Book round-trip flights from Singapore to Melbourne."
        },
        {
            "assigned_agent": "hotel_booking",
            "task_details": "Find family-friendly hotels in Melbourne."
        },
        {
            "assigned_agent": "car_rental",
            "task_details": "Arrange a car rental suitable for a family of four in Melbourne."
        },
        {
            "assigned_agent": "activities_booking",
            "task_details": "List family-friendly activities in Melbourne."
        },
        {
            "assigned_agent": "destination_info",
            "task_details": "Provide information about Melbourne as a travel destination."
        }
    ]
}
```

[Foundry notebook'торун жөндөө](../00-course-setup/README.md#жөндөөнү-текшерүү) кадамдарын аткарып, андан кийин [пландоо notebook'ун](../../../07-planning-design/code_samples/07-python-agent-framework.ipynb) иштетиңиз. Андагы брондоо куралдары симуляция гана, ошондуктан саякат кызматтарынын кирүү маалыматтары талап кылынбайт.

### Кайталануучу пландоо

Айрым тапшырмалар алмашууну же кайра пландоону талап кылат, анда бир кошумча тапшырманын натыйжасы кийинкисине таасир этет. Мисалы, агент учак билеттерин брондоп жатып, күтүлбөгөн маалымат форматын тапса, мейманкана брондоого өтөөрдөн мурун стратегиясын өзгөртүшү керек болушу мүмкүн.

Мындан тышкары, колдонуучунун пикири (мисалы, адам эртерээк учууну кааларын чечсе) планды жарым-жартылай кайра түзүүгө түрткү бериши мүмкүн. Бул динамикалык, кайталануучу ыкма акыркы чечимдин реалдуу дүйнөнүн чектөөлөрүнө жана колдонуучунун өзгөрүп турган каалоолоруна шайкеш болушун камсыз кылат.

Мисалы, код үлгүсү:

```python
import os
from agent_framework.foundry import FoundryChatClient
from azure.identity import AzureCliCredential
#.. same as previous code and pass on the user history, current plan

system_prompt = """You are a planner agent to optimize the
    Your job is to decide which agents to run based on the user's request.
    Below are the available agents specialized in different tasks:
    - FlightBooking: For booking flights and providing flight information
    - HotelBooking: For booking hotels and providing hotel information
    - CarRental: For booking cars and providing car rental information
    - ActivitiesBooking: For booking activities and providing activity information
    - DestinationInfo: For providing information about destinations
    - DefaultAgent: For handling general requests"""

user_message = "Create a travel plan for a family of 2 kids from Singapore to Melbourne"

response = client.create_response(
    input=user_message,
    instructions=system_prompt,
    context=f"Previous travel plan - {TravelPlan}",
)
# .. re-plan and send the tasks to respective agents
```

Татаал тапшырмаларды чечүү үчүн кененирээк пландоо жөнүндө Magentic One <a href="https://www.microsoft.com/research/articles/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks" target="_blank">блог постун</a> окуп көрүңүз.

## Жыйынтык

Бул макалада аныкталган жеткиликтүү агенттерди динамикалык түрдө тандай алган пландоочуну кантип түзсө болорунун мисалын карадык. Пландоочунун натыйжасы тапшырмаларды бөлүп, аларды аткаруу үчүн агенттерди дайындайт. Агенттердин тапшырманы аткарууга керектүү функцияларга/куралдарга кирүү мүмкүнчүлүгү бар деп эсептелет. Агенттерден тышкары, андан ары жөндөө үчүн рефлексия, жыйынтыктоочу жана кезектешип сүйлөшүү (round robin chat) сыяктуу башка паттерндерди кошсоңуз болот.

## Кошумча булактар

Magentic One – татаал тапшырмаларды чечүү үчүн жалпы багыттагы көп агенттүү система. Ал бир нече татаал агенттик бенчмарктарда таасирдүү натыйжаларды көрсөткөн. Булак: <a href="https://www.microsoft.com/research/articles/magentic-one-a-generalist-multi-agent-system-for-solving-complex-tasks" target="_blank">Magentic One</a>. Бул ишке ашырууда оркестратор тапшырмага тиешелүү пландарды түзүп, бул тапшырмаларды жеткиликтүү агенттерге тапшырат. Пландоодон тышкары оркестратор тапшырманын жүрүшүн көзөмөлдөө механизмин да колдонот жана керек болгондо кайра пландайт.

### Пландоо паттерни боюнча дагы суроолоруңуз барбы?

Башка окуучулар менен таанышуу, консультациялык сааттарга катышуу жана AI агенттер боюнча суроолоруңузга жооп алуу үчүн [Microsoft Foundry Discord](https://discord.com/invite/ATgtXmAS5D) серверине кошулуңуз.

## Мурунку сабак

[Ишенимдүү AI агенттерди түзүү](../06-building-trustworthy-agents/README.md)

## Кийинки сабак

[Көп агенттүү паттерн](../08-multi-agent/README.md)

---

**Эскертүү:** Бул документ AI жардамы менен которулду. Тактыкка аракет кылганыбызга карабастан, котормодо каталар же так эместиктер кездешиши мүмкүн. Негизги булак катары англис тилиндеги түп нуска эсептелет.

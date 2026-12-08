# Курсту орнотуу

## Киришүү

Бул сабакта курстун код мисалдарын кантип иштетүү керектиги каралат.

## Башка окуучуларга кошулуп, жардам алыңыз

Репону клондоодон мурун [AI Agents For Beginners Discord каналына](https://aka.ms/ai-agents/discord) кошулуңуз. Ал жерден орнотуу боюнча жардам алып, курс тууралуу суроолоруңузду берип, башка окуучулар менен байланыша аласыз.

## Бул репону клондоо же форк кылуу

Баштоо үчүн GitHub репозиторийин клондоп же форк кылып алыңыз. Ошондо курстун материалдарынын өзүңүздүн версияңыз пайда болуп, кодду иштетип, сынап жана өзгөртүп көрө аласыз!

Муну <a href="https://github.com/microsoft/ai-agents-for-beginners/fork" target="_blank">репону форк кылуу</a> шилтемесин басып жасасаңыз болот.

Эми курстун форк кылынган өз версияңыз төмөнкүдөй шилтемеде болушу керек:

![Форк кылынган репо](../../../00-course-setup/images/forked-repo.png)

### Тайыз клон (воркшоп / Codespaces үчүн сунушталат)

  >Толук тарыхты жана бардык файлдарды жүктөгөндө репозиторий чоң болушу мүмкүн (~3 ГБ). Эгер воркшопко гана катышып жатсаңыз же бир нече сабактын папкасы гана керек болсо, тайыз клон (shallow clone) же сейрек клон (sparse clone) алда канча азыраак жүктөйт.

#### Тез тайыз клон: минималдуу тарых, бардык файлдар

Төмөнкү буйруктардагы `<your-username>` сөзүн өзүңүздүн форкуңуздун URL'и менен алмаштырыңыз (же кааласаңыз, түп репонун URL'ин колдонуңуз).

Акыркы коммиттин тарыхын гана клондоо үчүн (аз көлөмдө жүктөлөт):

```bash
git clone --depth 1 https://github.com/<your-username>/ai-agents-for-beginners.git
```

Белгилүү бир бутакты (branch) клондоо үчүн:

```bash
git clone --depth 1 --branch <branch-name> https://github.com/<your-username>/ai-agents-for-beginners.git
```

#### Жарым-жартылай (сейрек) клон: минималдуу блобдор + тандалган папкалар гана

Бул ыкма partial clone жана sparse-checkout'ту колдонот (Git 2.25+ талап кылынат, partial clone'ду колдогон заманбап Git версиясы сунушталат):

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/<your-username>/ai-agents-for-beginners.git
```

Репонун папкасына өтүңүз:

```bash
cd ai-agents-for-beginners
```

Андан кийин кайсы папкалар керек экенин көрсөтүңүз (төмөнкү мисалда эки папка көрсөтүлгөн):

```bash
git sparse-checkout set 00-course-setup 01-intro-to-ai-agents
```

Клондоп, файлдарды текшергенден кийин, эгер сизге файлдар гана керек болуп, орун бошоткуңуз келсе (git тарыхысыз), репозиторийдин метаберилиштерин өчүрүңүз (💀кайра калыбына келбейт – Git'тин бардык мүмкүнчүлүктөрүн жоготосуз):

```bash
# zsh/bash
rm -rf .git
```

```powershell
# PowerShell
Remove-Item -Recurse -Force .git
```

#### GitHub Codespaces колдонуу (компьютерге чоң көлөмдөгү файлдарды жүктөбөө үчүн сунушталат)

- [GitHub интерфейси](https://github.com/codespaces) аркылуу бул репо үчүн жаңы Codespace түзүңүз.

- Жаңы түзүлгөн Codespace'тин терминалында жогорудагы тайыз/сейрек клон буйруктарынын бирин иштетип, керектүү сабак папкаларын гана Codespace'ке алып келиңиз.
- Милдеттүү эмес: Codespaces ичинде клондогондон кийин кошумча орун бошотуу үчүн .git'ти өчүрсөңүз болот (жогорудагы өчүрүү буйруктарын караңыз).
- Эскертүү: Эгер репону түз эле Codespaces'те ачкыңыз келсе (кошумча клондобостон), Codespaces devcontainer чөйрөсүн куруп, сизге керектүүдөн көбүрөөк ресурс бөлүшү мүмкүн экенин эске алыңыз.

#### Кеңештер

- Эгер өзгөртүп же коммит кылгыңыз келсе, клон URL'ин дайыма өзүңүздүн форкуңуз менен алмаштырыңыз.
- Кийин көбүрөөк тарых же файлдар керек болсо, аларды fetch кылып алсаңыз же sparse-checkout'ту кошумча папкаларды камтыгандай өзгөртсөңүз болот.

## Кодду иштетүү

Бул курста AI агенттерди түзүүнү иш жүзүндө үйрөнүү үчүн иштете турган Jupyter Notebook'тор топтому бар.

Код мисалдары `FoundryChatClient` менен **Microsoft Agent Framework (MAF)** колдонот. Ал **Microsoft Foundry** аркылуу **Microsoft Foundry Agent Service V2**'ге (Responses API) туташат.

Бардык Python notebook'тору `*-python-agent-framework.ipynb` деп аталган.

## Талаптар

- Python 3.12+
  - **ЭСКЕРТҮҮ**: Эгер сизде Python 3.12 орнотулбаса, аны сөзсүз орнотуңуз. Андан кийин requirements.txt файлындагы туура версиялар орнотулушу үчүн venv'ди python3.12 менен түзүңүз.

    >Мисал

    Python venv папкасын түзүңүз:

    ```bash
    python -m venv venv
    ```

    Андан кийин venv чөйрөсүн активдештириңиз:

    ```bash
    # zsh/bash
    source venv/bin/activate
    ```

    ```dos
    # Command Prompt for Windows
    venv\Scripts\activate
    ```

- .NET 10+: .NET колдонгон код мисалдары үчүн [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) же андан жаңы версиясын орнотуңуз. Андан кийин орнотулган .NET SDK версиясын текшериңиз:

    ```bash
    dotnet --list-sdks
    ```

- **Azure CLI** – аутентификация үчүн керек. [aka.ms/installazurecli](https://aka.ms/installazurecli) дарегинен орнотуңуз.
- **Azure жазылуусу** – Microsoft Foundry жана Microsoft Foundry Agent Service'ке кирүү үчүн.
- **Microsoft Foundry долбоору** – модели деплой кылынган долбоор (мисалы, `gpt-5-mini`). Төмөндөгү [1-кадамды](#1-кадам-microsoft-foundry-долбоорун-түзүү) караңыз.

Репозиторийдин түпкү папкасында код мисалдарын иштетүү үчүн керектүү бардык Python пакеттерин камтыган `requirements.txt` файлы бар.

Аларды репозиторийдин түпкү папкасында терминалга төмөнкү буйрукту жазып орното аласыз:

```bash
pip install -r requirements.txt
```

Карама-каршылыктар жана көйгөйлөр чыкпашы үчүн Python виртуалдык чөйрөсүн түзүүнү сунуштайбыз.

## VSCode'ду жөндөө

VSCode'до Python'дун туура версиясын колдонуп жатканыңызды текшериңиз.

![сүрөт](https://github.com/user-attachments/assets/a85e776c-2edb-4331-ae5b-6bfdfb98ee0e)

## Microsoft Foundry жана Microsoft Foundry Agent Service'ти жөндөө

### 1-кадам: Microsoft Foundry долбоорун түзүү

Notebook'торду иштетүү үчүн сизге модели деплой кылынган Microsoft Foundry **долбоору** керек. Долбоорду түз эле учурдагы Microsoft Foundry интерфейсинде түзүңүз, хаб (hub) талап кылынбайт.

1. [ai.azure.com](https://ai.azure.com) дарегине өтүп, Azure аккаунтуңуз менен кириңиз.
2. **Create project** баскычын басып, долбоорду түзүү үчүн көрсөтмөлөрдү аткарыңыз.
3. Долбоордо **Models + Endpoints** → **Deploy model** аркылуу моделди деплой кылыңыз (мисалы, `gpt-5-mini`).

### 2-кадам: Долбоордун эндпоинтин жана моделдин деплой атын алуу

Microsoft Foundry порталындагы долбооруңуздан:

- **Project Endpoint** – **Overview** барагына өтүп, эндпоинттин URL'ин көчүрүп алыңыз.

![Долбоордун эндпоинти](../../../00-course-setup/images/project-endpoint.png)

- **Model Deployment Name** – **Models + Endpoints** бөлүмүнө өтүп, деплой кылынган моделиңизди тандап, анын **Deployment name** атын жазып алыңыз (мисалы, `gpt-5-mini`).

### 3-кадам: `az login` аркылуу Azure'га кирүү

Көпчүлүк notebook'тор аутентификацияны **Azure CLI аркылуу кирүүңүз** менен жүргүзөт. Алар `azure-identity` пакетиндеги `AzureCliCredential` же `DefaultAzureCredential` колдонушат (экөө тең `az login` сессияңызды алат), ошондуктан API ачкычтары талап кылынбайт. Айрым сабактар жана кошумча интеграциялар API ачкычтарын колдонот, ошондуктан ар бир сабактын алдын ала талаптарынан кошумча чөйрө өзгөрмөлөрүн текшериңиз. Бул үчүн Azure CLI аркылуу кирген болушуңуз керек.

1. Эгер али орното элек болсоңуз, **Azure CLI'ды орнотуңуз**: [aka.ms/installazurecli](https://aka.ms/installazurecli)

2. Төмөнкү буйрукту иштетип **кириңиз**:

    ```bash
    az login
    ```

    Же браузери жок алыскы чөйрөдө/Codespace'те болсоңуз:

    ```bash
    az login --use-device-code
    ```

3. Эгер суралса, **жазылууңузду тандаңыз**: Foundry долбооруңуз бар жазылууну тандаңыз.

4. Кирип алганыңызды **текшериңиз**:

    ```bash
    az account show
    ```

> **Эмне үчүн `az login`?** Notebook'тор `azure-identity` пакетиндеги `AzureCliCredential` (же Azure CLI аркылуу кирүүңүздү да алган `DefaultAzureCredential`) менен аутентификацияланат. Демек, кирүү маалыматтарын Azure CLI сессияңыз берет, `.env` файлыңызда API ачкычтары же жашыруун маалыматтар болбойт. Бул [коопсуздуктун эң жакшы тажрыйбасы](https://learn.microsoft.com/azure/developer/ai/keyless-connections).

### 4-кадам: `.env` файлын түзүү

Мисал файлын көчүрүңүз:

```bash
# zsh/bash
cp .env.example .env
```

```powershell
# PowerShell
Copy-Item .env.example .env
```

`.env` файлын ачып, бул эки маанини толтуруңуз:

```env
AZURE_AI_PROJECT_ENDPOINT=https://<your-project>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-5-mini
```

| Өзгөрмө | Кайдан табуу керек |
|----------|-----------------|
| `AZURE_AI_PROJECT_ENDPOINT` | Foundry порталы → долбооруңуз → **Overview** барагы |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Foundry порталы → **Models + Endpoints** → деплой кылынган моделиңиздин аты |

Көпчүлүк сабактар үчүн ушул жетиштүү! Notebook'тор `az login` сессияңыз аркылуу автоматтык түрдө аутентификацияланат.

### 5-кадам: Python көз карандылыктарын орнотуу

```bash
pip install -r requirements.txt
```

Муну мурда түзгөн виртуалдык чөйрөңүздүн ичинде иштетүүнү сунуштайбыз.

## Кошумча жөндөө: Azure AI Search (5 жана 16-сабактар)

5-сабак (Агенттик RAG) жана 16-сабактын notebook'тору эч кандай кошумча Azure ресурстарысыз эле **эс тутумдагы билим базасы** менен иштей берет. Эгер аларды чыныгы **Azure AI Search** индексине туташтыргыңыз келсе, **16-сабактын notebook'у азырынча ачкычка негизделген аутентификацияны колдонорун** эске алыңыз: ал `AZURE_SEARCH_SERVICE_ENDPOINT` **жана** `AZURE_SEARCH_API_KEY` **экөө тең** коюлганда гана эс тутумдагы издөөдөн Azure AI Search'ке өтөт, болбосо эс тутумдагы издөөдө кала берет. Ошондуктан аны чыныгы индекс менен иштетүү үчүн администратордун ачкычын да коюшуңуз керек. Өзүңүздүн продакшн кодуңуз үчүн Microsoft Entra ID (RBAC) менен ачкычсыз аутентификация сунушталат. Бул курстун башка бардык жеринде колдонулган `az login` ыкмасына шайкеш келет.

Төмөнкү RBAC кадамдары жөндөө колдонмосундагы мисалдарга жана өзүңүздүн кодуңузга тиешелүү. Алар 16-сабактын notebook'унда ачкычсыз аутентификацияны иштетпейт. 16-сабак Azure AI Search'ти колдонуу үчүн дагы эле эндпоинтти да, администратордун ачкычын да талап кылат.

1. Издөө кызматыңызда **ролго негизделген кирүүнү иштетиңиз**:

    ```bash
    az search service update --name <service-name> --resource-group <resource-group> --auth-options aadOrApiKey
    ```

2. **Керектүү ролдорду өзүңүзгө дайындаңыз** (индекстерди түзүү/жүктөө жана сурам жөнөтүү үчүн):

    ```bash
    az role assignment create --assignee <your-user-or-principal-id> --role "Search Service Contributor" --scope $(az search service show -g <resource-group> -n <service-name> --query id -o tsv)
    az role assignment create --assignee <your-user-or-principal-id> --role "Search Index Data Contributor" --scope $(az search service show -g <resource-group> -n <service-name> --query id -o tsv)
    ```

3. **Эндпоинтти** `.env` файлыңызга **кошуңуз**:

| Өзгөрмө | Кайдан табуу керек |
|----------|-----------------|
| `AZURE_SEARCH_SERVICE_ENDPOINT` | Azure порталы → **Azure AI Search** ресурсуңуз → **Overview** → URL |
| `AZURE_SEARCH_API_KEY` | 16-сабактын notebook'унда Azure AI Search'ти иштетүү үчүн (эндпоинт менен бирге) талап кылынат, анткени ал ачкычка негизделген аутентификацияны колдонот. Azure порталы → **Settings** → **Keys** → негизги администратор ачкычы |

> **Эмне үчүн ачкычсыз?** Администратордун ачкычтары издөө кызматыңызга толук жазуу укугун берет жана `.env` файлдары аркылуу сыртка чыгып кетиши мүмкүн. RBAC менен анын ордуна `az login` аркылуу кирген идентификацияңыз колдонулат. Бул курстун notebook'тору колдонгон ачкычсыз Entra ID ыкмасы (`AzureCliCredential` / `DefaultAzureCredential` аркылуу). [Ролдорду колдонуп Azure AI Search'ке туташуу](https://learn.microsoft.com/azure/search/search-security-rbac) барагын караңыз.

Python жана .NET тилдериндеги индекс түзүүнүн толук мисалдарын [Azure AI Search жөндөө колдонмосунан](../../../00-course-setup/AzureSearch.md) караңыз.

## Azure OpenAI'ды түз чакырган сабактар үчүн кошумча жөндөө (6 жана 8-сабактар)

6 жана 8-сабактардагы айрым notebook'тор Microsoft Foundry долбоору аркылуу эмес, **Azure OpenAI**'ды түз (**Responses API** аркылуу) чакырат. Бул мисалдар мурда GitHub Models'ти колдончу, бирок ал эскирип калган жана Responses API'ды колдобойт. `.env` файлыңызга бул өзгөрмөлөрдү кошуңуз:

| Өзгөрмө | Кайдан табуу керек |
|----------|-----------------|
| `AZURE_OPENAI_ENDPOINT` | Azure порталы → **Azure OpenAI** ресурсуңуз → **Keys and Endpoint** → Endpoint (мисалы, `https://<your-resource>.openai.azure.com`) |
| `AZURE_OPENAI_DEPLOYMENT` | Responses API'ды колдогон деплой кылынган моделиңиздин аты (мисалы, `gpt-5-mini`) |
| `AZURE_OPENAI_API_KEY` | Милдеттүү эмес. `az login` / Entra ID ордуна ачкычка негизделген аутентификацияны колдонсоңуз гана керек |

> Responses API туруктуу `/openai/v1/` эндпоинтин колдонот, ошондуктан `api-version` талап кылынбайт. Ачкычсыз Entra ID аутентификациясын колдонуу үчүн `az login` аркылуу кириңиз.

## Альтернативдүү провайдер: MiniMax (OpenAI менен шайкеш)

[MiniMax](https://platform.minimaxi.com/) OpenAI менен шайкеш API аркылуу чоң контексттүү моделдерди (204K токенге чейин) сунуштайт. Microsoft Agent Framework'тун `OpenAIChatClient`'и OpenAI менен шайкеш каалаган эндпоинт менен иштегендиктен, `OpenAIChatClient` колдонгон сабактарда MiniMax'ты оңой эле алмаштыруучу катары колдонсоңуз болот.

`.env` файлыңызга бул өзгөрмөлөрдү кошуңуз:

| Өзгөрмө | Кайдан табуу керек |
|----------|-----------------|
| `MINIMAX_API_KEY` | [MiniMax Platform](https://platform.minimaxi.com/) → API Keys |
| `MINIMAX_BASE_URL` | `https://api.minimax.io/v1` колдонуңуз (демейки маани) |
| `MINIMAX_MODEL_ID` | Колдонула турган моделдин аты (мисалы, `MiniMax-M3`) |

**Модель мисалдары**: `MiniMax-M3` (сунушталат), `MiniMax-M2.7`, `MiniMax-M2.7-highspeed` (тезирээк жооп берет). Моделдердин аттары жана жеткиликтүүлүгү убакыт өткөн сайын өзгөрүшү мүмкүн, ал эми белгилүү бир моделге кирүү аккаунтуңузга жараша болушу мүмкүн.

`OpenAIChatClient` колдонгон код мисалдары (мисалы, 14-сабактагы мейманкана брондоо агымы) `MINIMAX_API_KEY` коюлганда MiniMax жөндөөлөрүңүздү автоматтык түрдө таап, колдонот.

## Альтернативдүү провайдер: Novita AI (OpenAI менен шайкеш)

[Novita AI](https://novita.ai/llm-api) ачык булактуу жана алдыңкы LLM'дер (DeepSeek, Llama, Qwen жана башкалар) үчүн OpenAI менен шайкеш API сунуштайт. Microsoft Agent Framework'тун `OpenAIChatClient`'и OpenAI менен шайкеш каалаган эндпоинт менен иштегендиктен, Novita AI'ды Azure OpenAI же OpenAI ордуна оңой эле колдонсоңуз болот.

`.env` файлыңызга бул өзгөрмөлөрдү кошуңуз:

| Өзгөрмө | Кайдан табуу керек |
|----------|-----------------|
| `NOVITA_API_KEY` | [Novita AI Dashboard](https://novita.ai/settings/key-management) → API Keys |
| `NOVITA_BASE_URL` | `https://api.novita.ai/openai/v1` колдонуңуз (демейки маани) |
| `NOVITA_MODEL_ID` | Колдонула турган моделдин аты (мисалы, `moonshotai/kimi-k3`) |

**Модель мисалдары**: `moonshotai/kimi-k3`, `zai-org/glm-5.2`, `deepseek/deepseek-v4-flash-0731`. Novita AI башка көптөгөн ачык булактуу модель үй-бүлөлөрүн да (Llama, Qwen, GLM жана башкалар) жайгаштырат. Жеткиликтүү моделдердин учурдагы тизмесин жана алардын ID'лерин [Novita AI модель китепканасынан](https://novita.ai/llm-api) караңыз.

Учурдагы мисалдар `NOVITA_*` өзгөрмөлөрүн автоматтык түрдө колдонбойт. Novita AI'ды колдонуу үчүн иштетип жаткан мисалыңызда `OpenAIChatClient`'ти түзүп жатканда бул маанилерди ачык берип коюңуз.

## Альтернативдүү провайдер: Foundry Local (моделдерди өз түзмөгүңүздө иштетүү)

[Foundry Local](https://foundrylocal.ai) – бул тил моделдерин OpenAI менен шайкеш API аркылуу **толугу менен өз компьютериңизде** жүктөп, башкарып жана тейлеген жеңил иштөө чөйрөсү. Булут талап кылынбайт.

Microsoft Agent Framework'тун `OpenAIChatClient`'и OpenAI менен шайкеш каалаган эндпоинт менен иштегендиктен, Foundry Local'ды Azure OpenAI'га локалдык алмаштыруучу катары оңой колдонсоңуз болот.

**1. Foundry Local'ды орнотуңуз**

```bash
# Windows
winget install Microsoft.FoundryLocal

# macOS
brew install foundrylocal
```

**2. Моделди жүктөп, иштетиңиз** (бул локалдык кызматты да иштетет):

```bash
foundry model list          # see available models
foundry model run phi-4-mini
```

**3. Моделди жүктөп, локалдык эндпоинтти иштетүү үчүн колдонулган Python SDK'ны орнотуңуз**:

```bash
pip install "foundry-local-sdk>=2.0.1,<3"
```

**4. Microsoft Agent Framework'ту локалдык моделиңизге багыттаңыз:**

```python
from foundry_local_sdk import Configuration, FoundryLocalManager
from agent_framework.openai import OpenAIChatCompletionClient

# Downloads (if needed) and loads the model, then starts the local OpenAI-compatible web service.
FoundryLocalManager.initialize(Configuration(app_name="ai_agents_for_beginners"))
manager = FoundryLocalManager.instance
model = manager.catalog.get_model("phi-4-mini")
if not model.is_cached:
    model.download()
model.load()
manager.start_web_service()

# Foundry Local serves the Chat Completions API, so use the Chat Completions client.
chat_client = OpenAIChatCompletionClient(
    base_url=manager.urls[0].rstrip("/") + "/v1",   # e.g. http://127.0.0.1:<port>/v1
    api_key="not-required",                          # Foundry Local does not check the key
    model=model.id,
)

agent = chat_client.as_agent(
    name="LocalAgent",
    instructions="You are a helpful assistant running fully on-device.",
)
```

> **Эскертүү:** Foundry Local OpenAI менен шайкеш **Chat Completions** эндпоинтин берет. Аны локалдык иштеп чыгуу жана интернетсиз сценарийлер үчүн колдонуңуз. **Responses API**'дын толук мүмкүнчүлүктөрү (абалды сактаган маектер ж.б.) үчүн Azure OpenAI же Microsoft Foundry долбоорун колдонуңуз.

## 8-сабак үчүн кошумча жөндөө (Bing Grounding агымы)

8-сабактагы шарттуу агым notebook'у Microsoft Foundry аркылуу **Bing grounding**'ди колдонот. Эгер ошол мисалды иштетүүнү пландасаңыз, `.env` файлыңызга бул өзгөрмөнү кошуңуз:

| Өзгөрмө | Кайдан табуу керек |
|----------|-----------------|
| `BING_CONNECTION_ID` | Microsoft Foundry порталы → долбооруңуз → **Management** → **Connected resources** → Bing туташууңуз → туташуунун ID'син көчүрүңүз |

## Көйгөйлөрдү чечүү

### macOS'то SSL сертификатын текшерүү каталары

Эгер macOS'то иштеп жатып, төмөнкүдөй катага туш болсоңуз:

```plaintext
ssl.SSLCertVerificationError: [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain
```

Бул macOS'тогу Python'дун белгилүү көйгөйү: системанын SSL сертификаттарына автоматтык түрдө ишеним көрсөтүлбөйт. Төмөнкү чечимдерди ирети менен сынап көрүңүз:

**1-вариант: Python'дун Install Certificates скриптин иштетүү (сунушталат)**

```bash
# Replace 3.XX with your installed Python version (e.g., 3.12 or 3.13):
/Applications/Python\ 3.XX/Install\ Certificates.command
```

**2-вариант: Notebook'уңузда `connection_verify=False` колдонуу (GitHub Models notebook'тору үчүн гана)**

6-сабактын notebook'унда (`06-building-trustworthy-agents/code_samples/06-system-message-framework.ipynb`) комментарийге алынган убактылуу чечим мурунтан эле бар. Сертификат каталары чыкканда `connection_verify=False` сабынан комментарийди алып салыңыз:

```python
client = ChatCompletionsClient(
    endpoint=endpoint,
    credential=AzureKeyCredential(token),
    connection_verify=False,  # Disable SSL verification if you encounter certificate errors
)
```

> **⚠️ Эскертүү:** SSL текшерүүсүн өчүрүү (`connection_verify=False`) сертификатты текшерүүнү өткөрүп жибергендиктен коопсуздукту төмөндөтөт. Муну иштеп чыгуу чөйрөсүндө убактылуу чечим катары гана колдонуңуз. Продакшнда эч качан колдонбоңуз.

**3-вариант: `truststore`'ду орнотуп, колдонуу**

```bash
pip install truststore
```

Андан кийин notebook'уңуздун же скриптиңиздин башына, ар кандай тармак чакырууларынан мурун, төмөнкүнү кошуңуз:

```python
import truststore
truststore.inject_into_ssl()
```

## Бир жерден мүдүрүлүп калдыңызбы?

Эгер бул жөндөөнү иштетүүдө көйгөйлөр чыкса, <a href="https://discord.gg/kzRShWzttr" target="_blank">Azure AI Community Discord</a> серверибизге кириңиз же <a href="https://github.com/microsoft/ai-agents-for-beginners/issues?WT.mc_id=academic-105485-koreyst" target="_blank">маселе (issue) ачыңыз</a>.

## Кийинки сабак

Эми бул курстун кодун иштетүүгө даярсыз. AI агенттердин дүйнөсүн үйрөнүүдө ийгилик каалайбыз!

[AI агенттерге киришүү жана аларды колдонуу учурлары](../01-intro-to-ai-agents/README.md)

---

**Эскертүү:** Бул документ AI жардамы менен которулду. Тактыкка аракет кылганыбызга карабастан, котормодо каталар же так эместиктер кездешиши мүмкүн. Негизги булак катары англис тилиндеги түп нуска эсептелет.

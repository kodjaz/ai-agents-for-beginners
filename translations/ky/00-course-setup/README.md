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

Foundry notebook'тору **Microsoft Agent Framework (MAF)** колдонот. `FoundryChatClient` сурамдарды **Foundry долбооруңуздагы Responses API'га** жөнөтөт. Агент жана анын Python куралдары ядродо (kernel) иштейт; `as_agent()` чакыруусу хостингдеги агентти жарыялабайт.

Төмөнкү нускамалар `*-python-agent-framework.ipynb` notebook'торуна тиешелүү. Башка Python мисалдарынын, анын ичинде өзүнчө Azure OpenAI жана локалдык модель notebook'торунун, өз алдын ала талаптары бар.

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

Notebook'торду иштетүү үчүн сизге модели деплой кылынган Microsoft Foundry **долбоору** керек. Эгер мындай долбоорго кирүү укугуңуз бар болсо, 2-кадамга өтүңүз. Болбосо, долбоорду учурдагы Microsoft Foundry интерфейсинде түзүңүз, хаб (hub) талап кылынбайт.

1. [ai.azure.com](https://ai.azure.com) дарегине өтүп, Azure аккаунтуңуз менен кириңиз.
2. **Create project** баскычын басып, долбоорду түзүү үчүн көрсөтмөлөрдү аткарыңыз.
3. Долбоордо **Build** → **Models** бөлүмүнө өтүп, колдоого алынган моделди тандап, деплой кылыңыз.

### 2-кадам: Долбоордун эндпоинтин жана моделдин деплой атын алуу

Microsoft Foundry порталындагы долбооруңуздан:

- **Project Endpoint** – **Overview** барагына өтүп, эндпоинттин URL'ин көчүрүп алыңыз.

![Долбоордун эндпоинти](../../../00-course-setup/images/project-endpoint.png)

- **Model Deployment Name** – **Build** → **Models** бөлүмүнө өтүп, деплой кылынган моделиңизди тандап, анын деплой атын жазып алыңыз.

### 3-кадам: `az login` аркылуу Azure'га кирүү

`az login` буйругун **Jupyter ядроңуз иштеген компьютердин же Codespace'тин** терминалында иштетиңиз. 1-кадамдагы долбоор жайгашкан жазылууну тандаңыз.

#### Жеке Microsoft аккаунттары

Azure'дун акысыз же колдонгонго жараша төлөнүүчү (pay-as-you-go) жазылуусу бар жеке Microsoft аккаунту (мисалы, `@hotmail.com` же `@outlook.com`) менен бул notebook'торду колдоно аласыз. Жумуш же окуу жайынын аккаунту же жаңы тенант **керек эмес**. Жазылууңуз Microsoft Entra тенантына мурунтан эле байланышкан, ал көбүнчө **Default Directory** деп аталат. Ошентсе да сизге жеткиликтүү модель деплойу жана квота керек; моделди чакыруу акы талап кылышы мүмкүн.

Azure порталында жазылууңуз бар каталогго өтүп, **Microsoft Entra ID → Overview → Tenant ID** маанисин көчүрүңүз. Эгер CLI'да керектүү жазылуу тандалып турса, `az account show --query tenantId -o tsv` ошол эле ID'ни берет. Төмөндөгү орун толтургучтарды (бурчтуу кашаалары менен кошо) алмаштырыңыз:

```azurecli
az login --tenant "<tenant-id>"
az account set --subscription "<subscription-id>"
```

> **Эмне үчүн `az login`?** Бул notebook'тор `AzureCliCredential` колдонот, ошондуктан редакторуңуз кэштеген башка аккаунт эмес, CLI'да сиз тандаган идентификация колдонулат. Моделдин API ачкычы талап кылынбайт. Адатта `--scope` берүүнүн **кереги жок**: SDK кызмат үчүн токенди өзү сурайт. Эгер CLI Foundry аудиториясы үчүн кайра кирүүнү ачык сураса, `az login --tenant "<tenant-id>" --scope https://ai.azure.com/.default` буйругун колдонуңуз. `https://` префиксин калтырыңыз.

#### Окуучуга долбоорго кирүү укугун берүү

Бул notebook'торду учурдагы деплой менен иштетүү үчүн **Foundry долбоорунда** **Foundry User** (мурдагы аты **Azure AI User**) ролун же анын ата-эне ресурсунан мурасталган, маалымат деңгээлиндеги (data-plane) тең маанилүү уруксаттарды колдонуңуз. Бул роль долбоордо моделди чакырууга жана агенттерди түзүүгө мүмкүндүк берет. Azure ресурсун көрүү же башкаруу уруксаты өзүнөн өзү маалымат деңгээлиндеги кирүү укугун бербейт. 1-кадамдагы долбоорду түзүү жана моделди деплой кылуу – өзүнчө администратордук тапшырмалар.

Ролду кошуудан мурун долбоордун **Access control (IAM)** бөлүмүнөн окуучунун кирүү укугун текшериңиз. Керек болсо, ошол деңгээлде ролдорду дайындоо уруксаты бар адамдан (мисалы, андагы **Owner**) төмөнкү буйрукту иштетүүсүн сураныңыз. Окуучунун email дарегин, тенант ID'син же жазылуу ID'син эмес, анын **долбоордун тенантындагы колдонуучу объектисинин ID'син** (user object ID) колдонуңуз. Окуучу аны киргенден кийин `az ad signed-in-user show --query id -o tsv` аркылуу ала алат. Долбоордун толук Azure **ресурс ID'син** (`/accounts/<account>/projects/<project>` менен бүтөт) порталдагы касиеттеринен көчүрүңүз; ал HTTPS эндпоинти **эмес**.

```azurecli
az role assignment create --assignee-object-id "<learner-object-id>" --assignee-principal-type User --role "53ca6127-db72-4b80-b1b0-d745d6d5456d" --scope "<project-resource-id>" --output none
```

Бул [Microsoft Learn: Foundry үчүн ролго негизделген кирүүнү башкаруу](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) барагында сунушталган туруктуу роль ID'си. Жаңы дайындоо күчүнө кириши үчүн бир нече мүнөт күтүңүз.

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
AZURE_AI_PROJECT_ENDPOINT=https://<your-foundry-account>.services.ai.azure.com/api/projects/<your-project-name>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-5-mini
```

| Өзгөрмө | Кайдан табуу керек |
|----------|-----------------|
| `AZURE_AI_PROJECT_ENDPOINT` | Foundry порталы → долбооруңуз → **Overview** барагы |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Foundry порталы → **Build** → **Models** → деплой кылынган моделиңиздин деплой аты |
| `AZURE_TENANT_ID` (милдеттүү эмес) | Токен сурамдарын долбоордун каталогуна бекитүү үчүн 3-кадамдагы тенант ID'син коюңуз. CLI'дагы активдүү каталогду колдонуу үчүн бош калтырыңыз. |

Көпчүлүк сабактар үчүн ушул жетиштүү! Notebook'тор `az login` сессияңыз аркылуу автоматтык түрдө аутентификацияланат.

### 5-кадам: Python көз карандылыктарын орнотуу

```bash
pip install -r requirements.txt
```

Муну мурда түзгөн виртуалдык чөйрөңүздүн ичинде иштетип, андан кийин ошол чөйрөнү notebook'тун Jupyter ядросу катары тандаңыз.

### Жөндөөнү текшерүү

- [ ] Ядронун чөйрөсүндө `az account show` буйругун иштетиңиз. `tenantId` менен жазылуунун `id` маанисин Azure порталында Foundry долбоору үчүн көрсөтүлгөн каталог жана жазылуу менен салыштырыңыз.
- [ ] `az account get-access-token --resource https://ai.azure.com --query expires_on -o tsv` буйругун иштетиңиз. Убакыт белгиси чыкса, Entra Foundry токенин берген болот; бул сурам токендин өзүн экранга чыгарбайт. Бул долбоордогу уруксаттарды **текшербейт**.
- [ ] Ошол жазылуудагы Foundry ресурсун жана долбоорун ачыңыз. Анын **Overview → Project endpoint** маанисин `.env` файлыңыздагы `AZURE_AI_PROJECT_ENDPOINT` менен, анын ичинде аккаунттун хост атын жана `/api/projects/<project-name>` бөлүгүн, салыштырыңыз. Деплой атын ошол эле долбоордон текшериңиз. URL'дин өзү эле жазылууну же тенантты көрсөтпөйт.
- [ ] `az login`, `az account set` же `.env` файлын өзгөрткөндөн кийин Jupyter ядросун кайра иштетип, notebook'ту биринчи уячадан баштап аткарыңыз. Алдын ала текшерүү конфигурацияны жана токен алууну текшерет; кызматка кирүү укугун агенттин биринчи иштетилиши текшерет. Жардам сураганда токендерди же купуя маалыматы жашырылбаган аккаунт чыгарылышын бөлүшпөңүз.

## Кошумча жөндөө: Foundry IQ (Azure AI Search; 5 жана 16-сабактар)

5 жана 16-сабактар демейки боюнча **эс тутумдагы билим базасын** колдонот. 5-сабак Search кызматына эч качан кайрылбайт. 16-сабак `AZURE_SEARCH_SERVICE_ENDPOINT` жана `AZURE_SEARCH_API_KEY` **экөө тең** коюлганда гана учурдагы индекске өтөт. Ал индекске сурам гана жөнөтөт, ошондуктан администратор ачкычын эмес, **сурам ачкычын** (query key) колдонуңуз. Индекстин талаалары үчүн [16-сабактын алдын ала талаптарын](../16-deploying-scalable-agents/README.md#алдын-ала-талаптар) караңыз.

Төмөнкү RBAC кадамдары индекс түзүү боюнча өзүнчө колдонмого жана өзүңүздүн кодуңузга тиешелүү. Сабактардын notebook'тору үчүн аларды өткөрүп жибериңиз; алар 16-сабакта ачкычсыз Search'ти иштетпейт.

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
| `AZURE_SEARCH_API_KEY` | 16-сабактагы кошумча интеграция үчүн: Azure порталы → издөө кызматыңыз → **Settings** → **Keys** → **Manage query keys** |

> **Эмне үчүн ачкычсыз?** Администратордун ачкычтары издөө кызматыңызга толук жазуу укугун берет жана `.env` файлдары аркылуу сыртка чыгып кетиши мүмкүн. RBAC менен анын ордуна `az login` аркылуу кирген идентификацияңыз колдонулат. Бул курстун notebook'тору колдонгон ачкычсыз Entra ID ыкмасы (`AzureCliCredential` / `DefaultAzureCredential` аркылуу). [Ролдорду колдонуп Azure AI Search'ке туташуу](https://learn.microsoft.com/azure/search/search-security-rbac) барагын караңыз.

Python жана .NET тилдериндеги индекс түзүүнүн толук мисалдарын [Azure AI Search жөндөө колдонмосунан](../../../00-course-setup/AzureSearch.md) караңыз.

## Azure OpenAI'ды түз чакырган notebook'тор үчүн кошумча жөндөө

2-сабактагы Azure OpenAI варианты жана 6-сабактагы системалык билдирүү notebook'у Foundry долбоору аркылуу эмес, **Azure OpenAI**'ды түз чакырат. Төмөнкү өзгөрмөлөрдү аларды колдонгон мисалдар үчүн гана коюңуз; алар `*-python-agent-framework.ipynb` үчүн талап кылынбайт.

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

8-сабактагы шарттуу иш агымынын мисалы **Grounding with Bing Search** колдонот. Ал Foundry долбооруңузга туташтырылган өзүнчө, акы төлөнүүчү Bing ресурсун, ошондой эле бул куралды колдогон моделдин деплойун талап кылат. Ресурсту түзүп, туташтырууну долбоордун администраторунан сураныңыз; notebook'ту күнүмдүк колдонгондорго долбоордогу даяр туташууну колдонуу уруксаты эле жетиштүү. Учурдагы жөндөө кадамдары үчүн [Агенттерди Bing Search куралдары менен негиздөө](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/bing-tools) барагын караңыз.

Мисалды иштетүүнү пландасаңыз, `.env` файлына бул өзгөрмөнү коюңуз:

| Өзгөрмө | Кайдан табуу керек |
|----------|-----------------|
| `BING_CONNECTION_ID` | Foundry долбооруңузда **Connections** бөлүмүн ачып, Bing Search туташуусун тандап, анын долбоордогу толук туташуу ID'син көчүрүңүз. [Bing Search жөндөө колдонмосун](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/bing-tools) караңыз. |

## Көйгөйлөрдү чечүү

### "Authentication failed against tenant" же AADSTS каталары

Долбоордун каталогун текшерип, андан кийин `az login --tenant "<tenant-id>"` буйругун иштетип, анын жазылуусун кайра тандаңыз. Эгер `AZURE_TENANT_ID` койгон болсоңуз, ал дал келиши керек. Интерактивдүү MFA же макулдук суроосу чыкса, аны аткарыңыз. Ката кайталана берсе, себебин аныктоо үчүн конкреттүү AADSTS кодун колдонуңуз; жаңы каталог түзүү учурдагы долбоорго кирүү укугун бербейт.

### 401 же 403 PermissionDenied

**401** адатта кызмат токенди кабыл албаганын билдирет: [Жөндөөнү текшерүү](#жөндөөнү-текшерүү) бөлүмүнөн кирүүнү, тенантты, долбоордун эндпоинтин жана токендин аудиториясын текшериңиз. Токен ийгиликтүү алынгандан кийинки **403** адатта кирген идентификацияда ошол долбоордо **Foundry User** ролу жок экенин билдирет. Кайра аракет кылуудан мурун иш жүзүндөгү дайындоону, анын деңгээлин жана күчүнө кирүү убактысын текшериңиз. Azure OpenAI моделин түз чакыруунун ийгиликтүү болушу Foundry Agent Service'ке кирүү укугуңуз бар экенин далилдебейт.

### Терминал иштейт, бирок notebook иштебейт

VS Code'до **Select Kernel** аркылуу `requirements.txt` орнотулган Python чөйрөсүн тандаңыз. Күмөн болсоңуз, notebook'то `import sys; print(sys.executable)` менен текшериңиз. Локалдык терминалдын, алыскы ядронун жана Codespace'тин ар биринин өзүнчө CLI сессиясы болушу мүмкүн. Ядро иштеген жерден кириңиз, `.env` маанилерин басып калган эски shell өзгөрмөлөрү жок экенин текшериңиз, ядрону кайра иштетип, биринчи уячадан баштап кайра аткарыңыз. VS Code'дун Azure аккаунту `az account show` көрсөткөн аккаунттан айырмаланышы мүмкүн; бул notebook'тор атайылап экинчисин колдонот.

Эгер башка мисал `DefaultAzureCredential` колдонсо, [анын кирүү маалыматтарынын чынжыры](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains) CLI'дан мурун чөйрөдө жөндөлгөн service principal'ды, башкарылуучу идентификацияны (managed identity) же кэштелген VS Code идентификациясын тандап алышы мүмкүн. Долбоордогу роль кайсы идентификацияга берилгенин текшериңиз. CLI'га негизделген локалдык көнүгүү үчүн кокустан тандалган идентификацияга уруксат бергендин ордуна `AzureCliCredential` колдонуңуз.

### Кирүү терезеси Windows'то иштебейт же алыскы чөйрөдө ачылбайт

Windows Web Account Manager (WAM) катасы чыкса, браузер аркылуу кирип көрүңүз: `az config set core.enable_broker_on_windows=false`, андан кийин `az login --tenant "<tenant-id>"` буйругун иштетиңиз. WAM'ды калыбына келтирүү үчүн бул параметрди кайра `true` кылыңыз. Codespaces, SSH же браузери жок башка чөйрөдө `az login --tenant "<tenant-id>" --use-device-code` буйругун **алыскы терминалда** иштетип, анын нускамаларын аткарыңыз. [Azure CLI аркылуу интерактивдүү кирүү](https://learn.microsoft.com/cli/azure/authenticate-azure-cli-interactively?view=azure-cli-latest) барагын караңыз.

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

**2-вариант: `truststore`'ду орнотуп, колдонуу**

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

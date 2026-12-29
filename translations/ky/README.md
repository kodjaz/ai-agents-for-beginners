# Жаңы баштагандар үчүн AI агенттер – Курс

![Жаңы баштагандар үчүн AI агенттер](../../images/repo-thumbnailv3.png)

## AI агенттерди түзүүнү баштоо үчүн керектүү бардык нерсени үйрөткөн курс

[![GitHub лицензиясы](https://img.shields.io/github/license/microsoft/ai-agents-for-beginners.svg)](https://github.com/microsoft/ai-agents-for-beginners/blob/master/LICENSE?WT.mc_id=academic-105485-koreyst)
[![GitHub салым кошкондор](https://img.shields.io/github/contributors/microsoft/ai-agents-for-beginners.svg)](https://GitHub.com/microsoft/ai-agents-for-beginners/graphs/contributors/?WT.mc_id=academic-105485-koreyst)
[![GitHub маселелер](https://img.shields.io/github/issues/microsoft/ai-agents-for-beginners.svg)](https://GitHub.com/microsoft/ai-agents-for-beginners/issues/?WT.mc_id=academic-105485-koreyst)
[![GitHub pull request'тер](https://img.shields.io/github/issues-pr/microsoft/ai-agents-for-beginners.svg)](https://GitHub.com/microsoft/ai-agents-for-beginners/pulls/?WT.mc_id=academic-105485-koreyst)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com?WT.mc_id=academic-105485-koreyst)

### 🌐 Көп тилдүү колдоо

Бул кыргызча котормо [Kodjaz](https://github.com/kodjaz) коомчулугу тарабынан даярдалды. Түп нускасы англис тилинде: [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners). Башка тилдердеги котормолорду [түп нусканын барагынан](../../README.md#-multi-language-support) таба аласыз.

[![GitHub байкоочулар](https://img.shields.io/github/watchers/microsoft/ai-agents-for-beginners.svg?style=social&label=Watch)](https://GitHub.com/microsoft/ai-agents-for-beginners/watchers/?WT.mc_id=academic-105485-koreyst)
[![GitHub форктор](https://img.shields.io/github/forks/microsoft/ai-agents-for-beginners.svg?style=social&label=Fork)](https://GitHub.com/microsoft/ai-agents-for-beginners/network/?WT.mc_id=academic-105485-koreyst)
[![GitHub жылдыздар](https://img.shields.io/github/stars/microsoft/ai-agents-for-beginners.svg?style=social&label=Star)](https://GitHub.com/microsoft/ai-agents-for-beginners/stargazers/?WT.mc_id=academic-105485-koreyst)

[![Microsoft Foundry Discord](https://dcbadge.limes.pink/api/server/ATgtXmAS5D)](https://discord.com/invite/ATgtXmAS5D)


## 🌱 Баштоо

Бул курстун сабактары AI агенттерди түзүүнүн негиздерин камтыйт. Ар бир сабак өз темасына арналган, ошондуктан каалаган жеринен баштай берсеңиз болот!

Сунушталган окуу жолун жана ар бир сабак боюнча кайталоо суроолорун көргүңүз келсе, [окуу колдонмосун (Study Guide)](../../STUDY_GUIDE.md) караңыз.

Эгер генеративдик AI моделдери менен биринчи жолу иштеп жатсаңыз, адегенде [Generative AI For Beginners](https://aka.ms/genai-beginners) курсубузду караңыз. Анда GenAI менен иштөө боюнча 21 сабак бар.

Бул репого [жылдызча (🌟) басып](https://docs.github.com/en/get-started/exploring-projects-on-github/saving-repositories-with-stars?WT.mc_id=academic-105485-koreyst) коюуну жана кодду иштетүү үчүн [форк кылууну](https://github.com/microsoft/ai-agents-for-beginners/fork) унутпаңыз.

### Башка окуучулар менен таанышып, суроолоруңузга жооп алыңыз

Эгер бир жерден мүдүрүлүп калсаңыз же AI агенттерди түзүү боюнча суроолоруңуз болсо, [Microsoft Foundry Discord](https://aka.ms/ai-agents/discord) серверибиздеги атайын каналга кошулуңуз.

### Сизге эмне керек

Курстун ар бир сабагында код мисалдары бар, алар `code_samples` папкасында жайгашкан. Өзүңүздүн көчүрмөңүздү түзүү үчүн [бул репону форк кылсаңыз](https://github.com/microsoft/ai-agents-for-beginners/fork) болот.

Негизги Python notebook'тору Microsoft Agent Framework агенттерин Jupyter ядроңузда (kernel) иштетип, Microsoft Foundry долбоорундагы Responses API'ды чакырат. Notebook'ту иштетүү агентти деплой кылбайт. Башкарылуучу промпт агенттер жана өз кодуңузду хостингдеги агент катары деплой кылуу кийинки сабактарда каралат.

- [Microsoft Foundry](https://aka.ms/ai-agents-beginners/ai-foundry) – булуттагы мисалдар үчүн Azure жазылуусу талап кылынат. Жеке Microsoft аккаунтун колдонсоңуз болот, жумуш же окуу жайынын аккаунту жана жаңы тенант талап кылынбайт. Кирүү жана долбоорго жетүү боюнча [Курсту орнотуу](./00-course-setup/README.md) бөлүмүн караңыз.

Бул курста Microsoft'тун төмөнкү AI агент фреймворктору жана кызматтары колдонулат:

- [Microsoft Agent Framework (MAF)](https://learn.microsoft.com/agent-framework/overview/)
- [Microsoft Foundry Agent Service](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

Айрым код мисалдары OpenAI менен шайкеш келген башка провайдерлерди да колдойт, мисалы [MiniMax](https://platform.minimaxi.com/). Ал чоң контексттүү моделдерди (204K токенге чейин) сунуштайт. Жөндөө боюнча толук маалыматты [Курсту орнотуу](./00-course-setup/README.md) бөлүмүнөн караңыз.

Курстун кодун иштетүү тууралуу кененирээк маалымат алуу үчүн [Курсту орнотуу](./00-course-setup/README.md) бөлүмүнө өтүңүз.

## 🙏 Жардам бергиңиз келеби?

Сунуштарыңыз барбы же жазуу же коддогу каталарды таптыңызбы? [Маселе (issue) ачыңыз](https://github.com/microsoft/ai-agents-for-beginners/issues?WT.mc_id=academic-105485-koreyst) же [pull request түзүңүз](https://github.com/microsoft/ai-agents-for-beginners/pulls?WT.mc_id=academic-105485-koreyst).

Кыргызча котормодо ката тапсаңыз, [Kodjaz](https://github.com/kodjaz) репосуна билдириңиз.



## 📂 Ар бир сабакта эмне бар

- README файлындагы жазуу түрүндөгү сабак жана бар болсо, видео
- Python жана/же .NET код мисалдары; булуттагы Python мисалдарынын көбү Microsoft Agent Framework менен Microsoft Foundry'ни колдонот
- Билимиңизди улантуу үчүн кошумча булактарга шилтемелер


## 🗃️ Сабактар

| **Сабак**                                     | **Текст жана код**                                 | **Видео**                                                  | **Кошумча окуу**                                                                       |
|-----------------------------------------------|----------------------------------------------------|------------------------------------------------------------|----------------------------------------------------------------------------------------|
| AI агенттерге киришүү жана аларды колдонуу учурлары | [Шилтеме](./01-intro-to-ai-agents/README.md)          | [Видео](https://youtu.be/3zgm60bXmQk?si=z8QygFvYQv-9WtO1)  | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Агенттик AI фреймворкторун изилдөө            | [Шилтеме](./02-explore-agentic-frameworks/README.md)  | [Видео](https://youtu.be/ODwF-EZo_O8?si=Vawth4hzVaHv-u0H)  | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Агенттик AI паттерндерин түшүнүү      | [Шилтеме](./03-agentic-design-patterns/README.md)     | [Видео](https://youtu.be/m9lM8qqoOEA?si=BIzHwzstTPL8o9GF)  | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Куралдарды колдонуу паттерни                   | [Шилтеме](./04-tool-use/README.md)                    | [Видео](https://youtu.be/vieRiPRx-gI?si=2z6O2Xu2cu_Jz46N)  | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Агенттик RAG                                  | [Шилтеме](./05-agentic-rag/README.md)                 | [Видео](https://youtu.be/WcjAARvdL7I?si=gKPWsQpKiIlDH9A3)  | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Ишенимдүү AI агенттерди түзүү                 | [Шилтеме](./06-building-trustworthy-agents/README.md) | [Видео](https://youtu.be/iZKkMEGBCUQ?si=jZjpiMnGFOE9L8OK ) | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Пландоо паттерни                              | [Шилтеме](./07-planning-design/README.md)             | [Видео](https://youtu.be/kPfJ2BrBCMY?si=6SC_iv_E5-mzucnC)  | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Көп агенттүү паттерн                           | [Шилтеме](./08-multi-agent/README.md)                 | [Видео](https://youtu.be/V6HpE9hZEx0?si=rMgDhEu7wXo2uo6g)  | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Метатааным паттерни                           | [Шилтеме](./09-metacognition/README.md)               | [Видео](https://youtu.be/His9R6gw6Ec?si=8gck6vvdSNCt6OcF)  | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Продакшндагы AI агенттер                      | [Шилтеме](./10-ai-agents-production/README.md)        | [Видео](https://youtu.be/l4TP6IyJxmQ?si=31dnhexRo6yLRJDl)  | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Агенттик протоколдорду колдонуу (MCP, A2A жана NLWeb) | [Шилтеме](./11-agentic-protocols/README.md)           | [Видео](https://youtu.be/X-Dh9R3Opn8)                                 | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| AI агенттер үчүн контекст инжиниринг         | [Шилтеме](./12-context-engineering/README.md)         | [Видео](https://youtu.be/F5zqRV7gEag)                                 | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |
| Агенттин эс тутумун башкаруу                  | [Шилтеме](./13-agent-memory/README.md)     |      [Видео](https://youtu.be/QrYbHesIxpw?si=vZkVwKrQ4ieCcIPx)                                                      |                                                                                        |
| Microsoft Agent Framework менен таанышуу      | [Шилтеме](./14-microsoft-agent-framework/README.md)                            |                                                            |                                                                                        |
| Компьютерди башкарган агенттерди (CUA) түзүү  | [Шилтеме](./15-browser-use/README.md)     |                                                            | [Шилтеме](https://docs.browser-use.com/examples/templates/playwright-integration)         |
| Масштабдалуучу агенттерди деплой кылуу           | [Шилтеме](./16-deploying-scalable-agents/README.md) |                                                    | [Шилтеме](https://learn.microsoft.com/azure/foundry/agents/overview)                   |
| Локалдык AI агенттерди түзүү                  | [Шилтеме](./17-creating-local-ai-agents/README.md)  |                                                    | [Шилтеме](https://learn.microsoft.com/azure/foundry-local/get-started)                    |
| AI агенттердин коопсуздугун камсыздоо         | [Шилтеме](./18-securing-ai-agents/README.md)  |                                                            | [Шилтеме](https://aka.ms/ai-agents-beginners/collection?WT.mc_id=academic-105485-koreyst) |

> **Эскертүү:** Бардык сабактардын README файлдары кыргызчага которулду. Код мисалдары жана код ичиндеги комментарийлер азырынча англис тилинде. Котормодо так эместик кездешсе, [англисче түп нускасын](../../README.md) караңыз.

## 🎒 Башка курстар

Биздин команда башка курстарды да даярдайт! Караңыз:

### LangChain
[![LangChain4j for Beginners](https://img.shields.io/badge/LangChain4j%20for%20Beginners-22C55E?style=for-the-badge&&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchain4j-for-beginners)
[![LangChain.js for Beginners](https://img.shields.io/badge/LangChain.js%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://aka.ms/langchainjs-for-beginners?WT.mc_id=m365-94501-dwahlin)
[![LangChain for Beginners](https://img.shields.io/badge/LangChain%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=0553D6)](https://github.com/microsoft/langchain-for-beginners?WT.mc_id=m365-94501-dwahlin)
---

### Azure / Edge / MCP / Агенттер
[![AZD for Beginners](https://img.shields.io/badge/AZD%20for%20Beginners-0078D4?style=for-the-badge&labelColor=E5E7EB&color=0078D4)](https://github.com/microsoft/AZD-for-beginners?WT.mc_id=academic-105485-koreyst)
[![Edge AI for Beginners](https://img.shields.io/badge/Edge%20AI%20for%20Beginners-00B8E4?style=for-the-badge&labelColor=E5E7EB&color=00B8E4)](https://github.com/microsoft/edgeai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![MCP for Beginners](https://img.shields.io/badge/MCP%20for%20Beginners-009688?style=for-the-badge&labelColor=E5E7EB&color=009688)](https://github.com/microsoft/mcp-for-beginners?WT.mc_id=academic-105485-koreyst)
[![AI Agents for Beginners](https://img.shields.io/badge/AI%20Agents%20for%20Beginners-00C49A?style=for-the-badge&labelColor=E5E7EB&color=00C49A)](https://github.com/microsoft/ai-agents-for-beginners?WT.mc_id=academic-105485-koreyst)

---

### Генеративдик AI сериясы
[![Generative AI for Beginners](https://img.shields.io/badge/Generative%20AI%20for%20Beginners-8B5CF6?style=for-the-badge&labelColor=E5E7EB&color=8B5CF6)](https://github.com/microsoft/generative-ai-for-beginners?WT.mc_id=academic-105485-koreyst)
[![Generative AI (.NET)](https://img.shields.io/badge/Generative%20AI%20(.NET)-9333EA?style=for-the-badge&labelColor=E5E7EB&color=9333EA)](https://github.com/microsoft/Generative-AI-for-beginners-dotnet?WT.mc_id=academic-105485-koreyst)
[![Generative AI (Java)](https://img.shields.io/badge/Generative%20AI%20(Java)-C084FC?style=for-the-badge&labelColor=E5E7EB&color=C084FC)](https://github.com/microsoft/generative-ai-for-beginners-java?WT.mc_id=academic-105485-koreyst)
[![Generative AI (JavaScript)](https://img.shields.io/badge/Generative%20AI%20(JavaScript)-E879F9?style=for-the-badge&labelColor=E5E7EB&color=E879F9)](https://github.com/microsoft/generative-ai-with-javascript?WT.mc_id=academic-105485-koreyst)

---

### Негизги билим
[![ML for Beginners](https://img.shields.io/badge/ML%20for%20Beginners-22C55E?style=for-the-badge&labelColor=E5E7EB&color=22C55E)](https://aka.ms/ml-beginners?WT.mc_id=academic-105485-koreyst)
[![Data Science for Beginners](https://img.shields.io/badge/Data%20Science%20for%20Beginners-84CC16?style=for-the-badge&labelColor=E5E7EB&color=84CC16)](https://aka.ms/datascience-beginners?WT.mc_id=academic-105485-koreyst)
[![AI for Beginners](https://img.shields.io/badge/AI%20for%20Beginners-A3E635?style=for-the-badge&labelColor=E5E7EB&color=A3E635)](https://aka.ms/ai-beginners?WT.mc_id=academic-105485-koreyst)
[![Cybersecurity for Beginners](https://img.shields.io/badge/Cybersecurity%20for%20Beginners-F97316?style=for-the-badge&labelColor=E5E7EB&color=F97316)](https://github.com/microsoft/Security-101?WT.mc_id=academic-96948-sayoung)
[![Web Dev for Beginners](https://img.shields.io/badge/Web%20Dev%20for%20Beginners-EC4899?style=for-the-badge&labelColor=E5E7EB&color=EC4899)](https://aka.ms/webdev-beginners?WT.mc_id=academic-105485-koreyst)
[![IoT for Beginners](https://img.shields.io/badge/IoT%20for%20Beginners-14B8A6?style=for-the-badge&labelColor=E5E7EB&color=14B8A6)](https://aka.ms/iot-beginners?WT.mc_id=academic-105485-koreyst)
[![XR Development for Beginners](https://img.shields.io/badge/XR%20Development%20for%20Beginners-38BDF8?style=for-the-badge&labelColor=E5E7EB&color=38BDF8)](https://github.com/microsoft/xr-development-for-beginners?WT.mc_id=academic-105485-koreyst)

---

### Copilot сериясы
[![Copilot for AI Paired Programming](https://img.shields.io/badge/Copilot%20for%20AI%20Paired%20Programming-FACC15?style=for-the-badge&labelColor=E5E7EB&color=FACC15)](https://aka.ms/GitHubCopilotAI?WT.mc_id=academic-105485-koreyst)
[![Copilot for C#/.NET](https://img.shields.io/badge/Copilot%20for%20C%23/.NET-FBBF24?style=for-the-badge&labelColor=E5E7EB&color=FBBF24)](https://github.com/microsoft/mastering-github-copilot-for-dotnet-csharp-developers?WT.mc_id=academic-105485-koreyst)
[![Copilot Adventure](https://img.shields.io/badge/Copilot%20Adventure-FDE68A?style=for-the-badge&labelColor=E5E7EB&color=FDE68A)](https://github.com/microsoft/CopilotAdventures?WT.mc_id=academic-105485-koreyst)

## 🌟 Коомчулукка ыраазычылык

Агенттик RAG'ды көрсөткөн маанилүү код мисалдарын кошкону үчүн [Shivam Goyal](https://www.linkedin.com/in/shivam2003/) мырзага ыраазычылык билдиребиз.

## Салым кошуу

Бул долбоор салымдарды жана сунуштарды кубаттайт. Көпчүлүк салымдар үчүн Contributor License Agreement (CLA) келишимине макул болушуңуз керек. Ал келишим сиз салымыңызды колдонуу укугун бизге берүүгө укуктуу экениңизди жана чындап эле ал укукту берип жатканыңызды тастыктайт. Кененирээк маалымат: <https://cla.opensource.microsoft.com>.

Pull request жөнөткөнүңүздө, CLA боту сизге CLA керекпи же жокпу автоматтык түрдө аныктап, PR'ды тиешелүү түрдө белгилейт (мисалы, статус текшерүүсү же комментарий). Боттун көрсөтмөлөрүн аткарсаңыз эле жетиштүү. Муну биздин CLA'ны колдонгон бардык репозиторийлер үчүн бир гана жолу жасайсыз.

Бул долбоор [Microsoft Ачык Код Жүрүм-турум Кодексин](https://opensource.microsoft.com/codeofconduct/) кабыл алган. Кененирээк маалымат алуу үчүн [Жүрүм-турум кодекси боюнча көп берилүүчү суроолорду](https://opensource.microsoft.com/codeofconduct/faq/) караңыз, же кошумча суроолоруңуз же пикирлериңиз болсо, [opencode@microsoft.com](mailto:opencode@microsoft.com) дарегине жазыңыз.

## Соода белгилери

Бул долбоордо долбоорлордун, продукттардын же кызматтардын соода белгилери же логотиптери камтылышы мүмкүн. Microsoft'тун соода белгилерин же логотиптерин уруксат менен колдонуу [Microsoft'тун соода белгилери жана бренд боюнча эрежелерине](https://www.microsoft.com/legal/intellectualproperty/trademarks/usage/general) баш ийиши керек.
Бул долбоордун өзгөртүлгөн версияларында Microsoft'тун соода белгилерин же логотиптерин колдонуу башаламандык жаратпашы же Microsoft демөөрчү экенин билдирбеши керек.
Үчүнчү тараптардын соода белгилерин же логотиптерин колдонуу ошол тараптардын саясаттарына баш ийет.

## Жардам алуу


Эгер AI тиркемелерин түзүүдө мүдүрүлүп калсаңыз же суроолоруңуз болсо, кошулуңуз:

[![Microsoft Foundry Discord](https://img.shields.io/badge/Discord-Azure_AI_Foundry_Community_Discord-blue?style=for-the-badge&logo=discord&color=5865f2&logoColor=fff)](https://aka.ms/foundry/discord)

Продукт боюнча пикириңиз болсо же иштеп жатканда ката чыкса, бул жерге кайрылыңыз:

[![Microsoft Foundry Developer Forum](https://img.shields.io/badge/GitHub-Azure_AI_Foundry_Developer_Forum-blue?style=for-the-badge&logo=github&color=000000&logoColor=fff)](https://aka.ms/foundry/forum)

---

**Эскертүү:** Бул документ AI жардамы менен которулду. Тактыкка аракет кылганыбызга карабастан, котормодо каталар же так эместиктер кездешиши мүмкүн. Негизги булак катары англис тилиндеги түп нуска эсептелет.

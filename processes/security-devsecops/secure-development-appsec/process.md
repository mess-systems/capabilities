# M-APPSEC. Безопасная разработка (AppSec)

> Формат модуля: [`SCHEMA.md`](../../../SCHEMA.md). Стандарт модели: ArchiMate 4.

Охватывает практики безопасного проектирования и кодирования (shift-left): моделирование угроз, требования и стандарты ИБ к ПО и инфраструктуре, безопасную архитектуру, SAST/SCA/проверки кода, тестирование безопасности и DAST/пентест в предпродуктивной среде.

## 0. Место в каталоге и привязка к открытым стандартам

Модуль `M-APPSEC` относится к разделу «Кибербезопасность и безопасная разработка (AppSec / DevSecOps)» (см. [`TAXONOMY.md`](../../../TAXONOMY.md)). Привязка построена только на открытых стандартах:

| Стандарт | Код | Что покрывает в этом модуле |
|---|---|---|
| [NIST SSDF 1.1](https://csrc.nist.gov/projects/ssdf) | PO.4, PW.1, PW.2, PW.4, PW.5, PW.6, PW.7, PW.8, PW.9 | критерии безопасности ПО, проектирование, переиспользование, безопасное кодирование, сборка, ревью и тестирование |
| [OWASP SAMM v2.2.0](https://owaspsamm.org/model/) | Threat Assessment, Security Requirements, Secure Architecture, Secure Build, Secure Deployment, Architecture Assessment, Requirements-driven Testing, Security Testing | практики Design, Implementation и Verification для безопасного ПО |
| [DevSecOps Assessment Framework](https://github.com/Jet-Security-Team/DevSecOps-Assessment-Framework) | T-DEV-COMP, T-DEV-SRC, T-CODE-SPC, T-CODE-SST, T-CODE-SC, T-PREPROD-DAST, T-PREPROD-PENTEST, T-PREPROD-SECTEST, T-PREPROD-MANSEC, P-REQ-TM, P-REQ-RD, P-REQ-CR, P-REQ-STDR-App, P-REQ-STDR-Infr | требования ИБ, композиционный/статический/IaC-анализ и проверки в preprod |

> В модуле указаны только коды и названия практик DAF (T-DEV-COMP, T-DEV-SRC, T-CODE-SPC, T-CODE-SST, T-CODE-SC, T-PREPROD-DAST, T-PREPROD-PENTEST, T-PREPROD-SECTEST, T-PREPROD-MANSEC, P-REQ-TM, P-REQ-RD, P-REQ-CR, P-REQ-STDR-App, P-REQ-STDR-Infr). Лицензия Beer-Ware Revision 42.

## 1. Motivation

### Stakeholder
| ID | Stakeholder | Интерес |
|---|---|---|
| stk-appsec | Команда AppSec | раннее выявление архитектурных и кодовых дефектов безопасности |
| stk-dev | Разработчики | понятные стандарты безопасного кода и проверки без ложных блокировок |
| stk-qa | Инженеры тестирования | негативные сценарии безопасности в регрессионных тестах |

### Driver
| ID | Driver |
|---|---|
| drv-late | Уязвимости архитектуры и логики дорого исправлять после релиза |
| drv-gaps | Типовые ошибки кодирования и IaC попадают в продуктив |

### Assessment
| ID | Assessment | Что оценивает |
|---|---|---|
| asm-appsec | Охват практик AppSec по SDLC | доля критичных продуктов с моделью угроз, SAST/SCA и тестами ИБ |

### Goal
| ID | Goal |
|---|---|
| goal-design | Риски и требования ИБ определяются на этапе проектирования |
| goal-auto | SAST, SCA и проверки IaC встроены в каждый запрос на слияние |
| goal-verify | Перед выпуском критичных сервисов выполняются DAST и тесты ИБ |

### Outcome
| ID | Outcome | Как измерить |
|---|---|---|
| out-tm | Покрытие моделированием угроз | доля новых критичных фич и систем с проведённой моделью угроз |
| out-gate | Автоматические проверки в CI | доля активных репозиториев с включёнными SAST/SCA/IaC |

### Principle
| ID | Principle |
|---|---|
| prn-shift | Дефекты безопасности ищутся максимально близко к месту их появления |
| prn-std | Стандартные защищённые компоненты предпочтительнее самописной криптографии и авторизации |

### Requirement
Требования ссылаются на типовые требования каталога `requirements` через свойство `requirementId`. Полный список — в [`requirements-module.yaml`](requirements-module.yaml).

| ID | Требование | requirementId |
|---|---|---|
| req-tm | Моделирование угроз и стандарты ИБ | T-SEC-009 |
| req-sast | SAST, SCA и проверки IaC в CI | T-SEC-010 |
| req-dast | DAST и автотесты ИБ в preprod | T-SEC-011 |
| req-manual | Ручные проверки и пентест в preprod | T-SEC-012 |
| req-nosec | **Ограничение:** Запрет секретов в коде | T-IAM-027 |

## 2. Типовое решение

| Элемент модели | Тип ArchiMate 4 | Роль в решении |
|---|---|---|
| Инженер AppSec | ROLE | ведёт стандарты, моделирование угроз и экспертные проверки |
| Разработчик | ROLE | пишет безопасный код и устраняет находки сканеров |
| Проектирование с учётом угроз | PROCESS | выдача требований ИБ, threat modeling и архитектурное ревью |
| Автоматическое и ручное тестирование ИБ | PROCESS | SAST/SCA/IaC в CI, DAST и пентест в preprod |
| Платформа SAST / SCA / IaC | APPLICATION_COMPONENT | анализ исходного кода, библиотек и манифестов |
| Платформа DAST и стенды preprod | APPLICATION_COMPONENT | динамические проверки работающих сервисов |
| Стандарты ИБ и модели угроз | DATA_OBJECT | базовые требования к приложениям и инфраструктуре |
| Сервис сопровождения AppSec | SERVICE | консультации, ревью и настройка барьеров качества |

Эталонная модель в формате ArchiMate 4: [`reference-model.arch.json`](reference-model.arch.json) (виды `motivation`, `solution`, `groupings`, `roadmap`).

## 3. Группировки

| Группировка | Кто входит | Наследуемые требования |
|---|---|---|
| `externally-exposed-apps` | сервисы с публичными точками входа или критичными данными | T-SEC-009, T-SEC-010, T-SEC-011, T-SEC-012 |

## 4. Дорожная карта (Implementation & Migration)

| Plateau | Состояние | Assessment (разрыв) | Work Package | Deliverable |
|---|---|---|---|---|
| PL-0 «Проверки от случая к случаю» | ревью ИБ проводится только перед крупными авариями или аудитом | ASM-1: нет стандартов и сканеров в CI | WP-1 Стандарты ИБ и SAST/SCA в CI | DL-1 Базовые стандарты и проверки в PR |
| PL-1 «Базовый shift-left» | код и зависимости автоматически проверяются при сборке | ASM-2: нет моделирования угроз и DAST | WP-2 Threat modeling и DAST в preprod | DL-2 Шаблоны моделей угроз и сканирование preprod |
| PL-2 «Встроенный AppSec» | требования, код и стенды проверяются системно | ASM-3: нет регулярных ручных проверок критичных изменений | WP-3 Целевой пентест и автотесты ИБ | DL-3 Регламент ручных проверок и регрессия ИБ |
| PL-3 «Зрелая безопасная разработка» | безопасность проверяется на каждом шаге от дизайна до релиза | — | — | — |

Каждый Work Package реализуется через proposal в модели: агент предлагает изменения, человек принимает.

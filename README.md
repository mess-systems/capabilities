# mess-systems/capabilities

Модульный каталог возможностей компании (capabilities) на ArchiMate 4 и открытых стандартах. Каталог связывает типовые требования из [mess-systems/requirements](https://github.com/mess-systems/requirements) и эталонные архитектуры из [mess-systems/blueprints](https://github.com/mess-systems/blueprints) с моделями в [mess-systems/linked-workspace](https://github.com/mess-systems/linked-workspace). Проект mess.systems.

## Зачем

Каждая возможность или процесс описаны один раз в виде модуля: зачем они нужны (Motivation), какие требования к ним относятся, какое типовое решение их реализует и каким путём к нему перейти (Plateau, Work Package). Модуль можно подключить к модели архитектуры целиком, а требования модуля автоматически распространяются на группы систем.

Каталог содержит **33 сквозных модуля** (1381 элементов, 1533 связей ArchiMate 4, 125 новых типовых требований поверх каталога `mess-systems/requirements`), сгруппированных в четыре раздела:

1. управление ИТ и управление услугами (9);
2. инфраструктура, платформы и инженерия поставки (8);
3. кибербезопасность и безопасная разработка (10);
4. управление ИИ и внедрение ИИ (6).

Дальше формат расширяется на другие домены: данные, продажи, продукт, финансы, HR и другие.

Состав каталога строится **только на открытых стандартах**: COBIT 7, ITIL (Version 5) и ITIL 4, NIST CSF 2.0, NIST SSDF 1.1, OWASP SAMM v2.2.0, DORA, NIST AI RMF 1.0, ISO/IEC 42001:2023 и открытый DevSecOps Assessment Framework. Полное оглавление и матрица покрытия стандартов — в [`TAXONOMY.md`](TAXONOMY.md). Формат модуля описан в [`SCHEMA.md`](SCHEMA.md).

## Структура

```text
README.md
TAXONOMY.md                  оглавление по открытым стандартам и матрица покрытия
SCHEMA.md                    формат модуля (ArchiMate 4)
LICENSE                      CC BY 4.0
processes/
  it-governance-itsm/        раздел 1: управление ИТ и управление услугами (9)
  infra-platform-delivery/   раздел 2: инфраструктура, платформы и инженерия поставки (8)
  security-devsecops/        раздел 3: кибербезопасность и безопасная разработка (10, включая M-SECRETS)
  ai-governance-mlsecops/    раздел 4: управление ИИ и внедрение ИИ (6)
```

В каждой папке модуля находятся:
- `process.md` — описание процесса (Motivation, Solution, Groupings, Roadmap);
- `requirements-module.yaml` — манифест модуля (переиспользуемые и новые требования, группировки, стандарты);
- `requirements/T-<DOM>-NNN.md` — новые типовые требования в формате `mess-systems/requirements`;
- `reference-model.arch.json` — валидная ArchiMate 4 модель для `linked-workspace` (4 вида: `motivation`, `solution`, `groupings`, `roadmap`).

## Каталог сквозных модулей

### 1. Управление ИТ и управление услугами (9)

| Модуль | Название | Элементы / связи | Требования (переисп. / новые) |
|---|---|---|---|
| [`M-IT-GOV`](processes/it-governance-itsm/it-governance-strategy/process.md) | Управление ИТ, стратегия и портфель | 50 / 53 | 1 / 4 |
| [`M-EA-INNOV`](processes/it-governance-itsm/enterprise-architecture-innovation/process.md) | Корпоративная архитектура и инновации | 45 / 45 | 1 / 3 |
| [`M-FIN-VENDOR`](processes/it-governance-itsm/finance-vendors/process.md) | Бюджет, затраты и поставщики | 44 / 46 | 2 / 3 |
| [`M-SERVICE-SLA`](processes/it-governance-itsm/service-catalog-sla/process.md) | Каталог услуг, дизайн сервисов и SLA | 39 / 41 | 1 / 3 |
| [`M-REQ-PPM`](processes/it-governance-itsm/requirements-programs-projects/process.md) | Управление требованиями, программами и проектами | 40 / 42 | 1 / 3 |
| [`M-ORG-KM`](processes/it-governance-itsm/org-change-people-knowledge/process.md) | Организационные изменения, кадры и знания | 43 / 46 | 2 / 4 |
| [`M-ITSM-IRP`](processes/it-governance-itsm/incidents-requests-problems/process.md) | Инциденты, запросы и управление проблемами | 43 / 47 | 2 / 4 |
| [`M-GRC-AUDIT`](processes/it-governance-itsm/quality-risk-compliance-audit/process.md) | Качество, риски ИТ, соответствие и аудит | 44 / 48 | 2 / 4 |
| [`M-DATA-MGT`](processes/it-governance-itsm/data-management/process.md) | Управление данными | 40 / 44 | 1 / 4 |

### 2. Инфраструктура, платформы и инженерия поставки (8)

| Модуль | Название | Элементы / связи | Требования (переисп. / новые) |
|---|---|---|---|
| [`M-PLATFORM`](processes/infra-platform-delivery/platform-infrastructure/process.md) | Платформенная инженерия и инфраструктура | 38 / 40 | 1 / 3 |
| [`M-SW-ENG`](processes/infra-platform-delivery/software-engineering/process.md) | Разработка ПО и инженерные практики | 39 / 42 | 1 / 4 |
| [`M-CICD`](processes/infra-platform-delivery/cicd-delivery-automation/process.md) | CI/CD и автоматизация поставки | 41 / 45 | 1 / 4 |
| [`M-CHG-REL`](processes/infra-platform-delivery/change-release-management/process.md) | Управление изменениями и релизами | 40 / 43 | 1 / 4 |
| [`M-DB-CHANGE`](processes/infra-platform-delivery/database-change-management/process.md) | Управление изменениями баз данных | 36 / 38 | 1 / 3 |
| [`M-CMDB-ITAM`](processes/infra-platform-delivery/asset-configuration-management/process.md) | Управление активами и конфигурациями (ITAM и CMDB) | 36 / 37 | 1 / 2 |
| [`M-OPS-OBS`](processes/infra-platform-delivery/operations-observability-capacity/process.md) | Эксплуатация, наблюдаемость, доступность и мощности | 42 / 49 | 3 / 4 |
| [`M-CONTINUITY`](processes/infra-platform-delivery/continuity-dr/process.md) | Непрерывность ИТ-услуг и аварийное восстановление | 40 / 44 | 1 / 4 |

### 3. Кибербезопасность и безопасная разработка (AppSec / DevSecOps) (10)

| Модуль | Название | Элементы / связи | Требования (переисп. / новые) |
|---|---|---|---|
| [`M-SEC-GOV`](processes/security-devsecops/security-governance-risk/process.md) | Управление ИБ, политики, роли и риски ИБ | 42 / 46 | 2 / 4 |
| [`M-IAM`](processes/security-devsecops/identity-access-management/process.md) | Управление идентичностями и доступом (IAM) | 52 / 62 | 30 / 3 |
| [`M-DATA-SEC`](processes/security-devsecops/data-security-cryptography/process.md) | Безопасность данных и криптография | 38 / 43 | 2 / 4 |
| [`M-SUPPLY-CHAIN`](processes/security-devsecops/supply-chain-artifacts/process.md) | Безопасность цепочки поставок, зависимостей и артефактов | 41 / 46 | 2 / 4 |
| [`M-APPSEC`](processes/security-devsecops/secure-development-appsec/process.md) | Безопасная разработка (AppSec) | 41 / 45 | 1 / 4 |
| [`M-VULN-MGT`](processes/security-devsecops/vulnerability-defect-management/process.md) | Управление уязвимостями и дефектами ИБ | 39 / 42 | 1 / 4 |
| [`M-RUNTIME-SEC`](processes/security-devsecops/platform-network-runtime-security/process.md) | Безопасность платформ, сетей и среды исполнения | 40 / 45 | 2 / 5 |
| [`M-SECOPS-IR`](processes/security-devsecops/secops-monitoring-response/process.md) | Мониторинг ИБ, реагирование и восстановление | 45 / 53 | 5 / 4 |
| [`M-SEC-EDU`](processes/security-devsecops/security-awareness-culture/process.md) | Обучение, осведомлённость и культура ИБ | 38 / 40 | 1 / 4 |
| [`M-SECRETS`](processes/security-devsecops/secrets-management/process.md) | Управление секретами | 65 / 89 | 7 / 7 |

### 4. Управление ИИ и внедрение ИИ (AI Governance / MLSecOps) (6)

| Модуль | Название | Элементы / связи | Требования (переисп. / новые) |
|---|---|---|---|
| [`M-AI-GOV`](processes/ai-governance-mlsecops/ai-governance-roles-risk/process.md) | Управление ИИ, политики, роли и риски ИИ | 43 / 49 | 3 / 4 |
| [`M-AI-MAP`](processes/ai-governance-mlsecops/ai-impact-mapping/process.md) | Картирование и оценка воздействия систем ИИ | 38 / 41 | 1 / 3 |
| [`M-AI-DATA`](processes/ai-governance-mlsecops/ai-data-knowledge/process.md) | Данные и базы знаний для систем ИИ | 37 / 40 | 2 / 3 |
| [`M-AI-MLSECOPS`](processes/ai-governance-mlsecops/ai-lifecycle-evals-mlsecops/process.md) | Жизненный цикл моделей ИИ, evals и MLSecOps | 40 / 45 | 1 / 5 |
| [`M-AI-GUARD`](processes/ai-governance-mlsecops/ai-runtime-guardrails/process.md) | Защита ИИ в эксплуатации, guardrails и мониторинг | 43 / 52 | 5 / 4 |
| [`M-AI-VENDOR`](processes/ai-governance-mlsecops/ai-third-party-providers/process.md) | Внешние ИИ-провайдеры и третьи стороны | 39 / 45 | 3 / 3 |

## Связь с mess-systems/requirements

- Типовые требования хранятся в формате каталога `requirements`: один файл `T-<DOM>-NNN.md` с YAML front matter по [`templates/typical-requirement.md`](https://github.com/mess-systems/requirements/blob/main/templates/typical-requirement.md).
- Существующие требования из `mess-systems/requirements` переиспользуются по ID без дублирования; новые требования модулей получили уникальные свободные номера в соответствующих доменах (`T-GOV`, `T-BIZ`, `T-ITSM`, `T-COLLAB`, `T-DATA`, `T-INFRA`, `T-SDLC`, `T-OBS`, `T-IAM`, `T-SEC`, `T-NET`, `T-AI`, `T-ADLC`).
- Проект принимает требования через [`adoption.yaml`](https://github.com/mess-systems/requirements/blob/main/adoption.yaml) в режимах `inherit`, `refine`, `waive`.

## Связь с linked-workspace

- Типовое решение каждого модуля — модель `reference-model.arch.json` в формате ArchiMate 4 (`elements`, `relations`, `views`, семантические `GROUPING` с `memberIds` и связями `AGGREGATION` на `REQUIREMENT`).
- Модели проходят валидацию актуальным валидатором ArchiMate 4 из [mess-systems/linked-workspace](https://github.com/mess-systems/linked-workspace) (`validate:archjson`).

## Внешние стандарты и атрибуция

- [COBIT 7](https://www.isaca.org/resources/cobit) (ISACA, 19.11.2026) и [ITIL (Version 5)](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154) (PeopleCert) — основа разделов 1 и 2.
- [DORA capabilities](https://dora.dev/capabilities/) — практики инженерной поставки раздела 2.
- [NIST CSF 2.0](https://www.nist.gov/cyberframework), [NIST SSDF 1.1](https://csrc.nist.gov/projects/ssdf), [OWASP SAMM v2.2.0](https://owaspsamm.org/model/) — основа раздела 3.
- [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework), [ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html) — основа раздела 4.
- [Jet-Security-Team/DevSecOps-Assessment-Framework](https://github.com/Jet-Security-Team/DevSecOps-Assessment-Framework) (DAF), команда DevSecOps АО «Инфосистемы Джет», лицензия Beer-Ware (Revision 42) — в каталоге используются только коды и названия практик (включая блок MLSecOps); тексты практик не копируются.

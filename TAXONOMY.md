# Оглавление каталога возможностей

Каталог собран **только из открытых стандартов и фреймворков** (clean-room). Названия модулей — это названия практик, целей и категорий этих стандартов; у каждого модуля указан официальный код источника.

Проверка версий стандартов: 24.12.2026 (см. раздел 6).

Идентификатор модуля: `M-<источник>-<код>`, например `M-COBIT-DSS05`, `M-ITIL-ISM`, `M-CSF-PR.AA`, `M-DAF-T-DEV-SM`. Если одна тема есть в нескольких стандартах, основной модуль один, а остальные коды указаны в колонке «Также».

Четыре раздела каталога:
1. [Управление ИТ и управление услугами](#1-управление-ит-и-управление-услугами)
2. [Инфраструктура, платформы и инженерия поставки](#2-инфраструктура-платформы-и-инженерия-поставки)
3. [Кибербезопасность и безопасная разработка](#3-кибербезопасность-и-безопасная-разработка-appsec--devsecops)
4. [Управление ИИ и внедрение ИИ](#4-управление-ии-и-внедрение-ии)

## 1. Управление ИТ и управление услугами

Опора: [COBIT 7](https://www.isaca.org/resources/cobit) (ISACA, 19.11.2026; пять доменов, сорок целей) и [ITIL (Version 5)](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154) (PeopleCert; 34 практики, названия совпадают с ITIL 4).

### 1.1 COBIT 7: управление (governance), домен EDM
| Модуль | Цель COBIT |
|---|---|
| M-COBIT-EDM01 | Ensured Governance Framework Setting and Maintenance |
| M-COBIT-EDM02 | Ensured Benefits Delivery |
| M-COBIT-EDM03 | Ensured Risk Optimization |
| M-COBIT-EDM04 | Ensured Resource Optimization |
| M-COBIT-EDM05 | Ensured Stakeholder Engagement |

### 1.2 COBIT 7: менеджмент, домен APO (Align, Plan and Organise)
| Модуль | Цель COBIT | Также |
|---|---|---|
| M-COBIT-APO01 | Managed I&T Management Framework | |
| M-COBIT-APO02 | Managed Strategy | ITIL Strategy management |
| M-COBIT-APO03 | Managed Enterprise Architecture | ITIL Architecture management |
| M-COBIT-APO04 | Managed Innovation | |
| M-COBIT-APO05 | Managed Portfolio | ITIL Portfolio management |
| M-COBIT-APO06 | Managed Budget and Costs | ITIL Service financial management |
| M-COBIT-APO07 | Managed Human Resources | ITIL Workforce and talent management |
| M-COBIT-APO08 | Managed Relationships | ITIL Relationship management |
| M-COBIT-APO09 | Managed Service Agreements | ITIL Service level management, Service catalog management |
| M-COBIT-APO10 | Managed Vendors | ITIL Supplier management |
| M-COBIT-APO11 | Managed Quality | |
| M-COBIT-APO12 | Managed Risk | ITIL Risk management |
| M-COBIT-APO13 | Managed Security | ITIL Information security management |
| M-COBIT-APO14 | Managed Data | |

### 1.3 COBIT 7: менеджмент, домены BAI, DSS, MEA (кроме тем раздела 2)
| Модуль | Цель COBIT | Также |
|---|---|---|
| M-COBIT-BAI01 | Managed Programs | |
| M-COBIT-BAI02 | Managed Requirements Definition | ITIL Business analysis |
| M-COBIT-BAI05 | Managed Organizational Change | ITIL Organizational change management |
| M-COBIT-BAI08 | Managed Knowledge | ITIL Knowledge management |
| M-COBIT-BAI11 | Managed Projects | ITIL Project management |
| M-COBIT-DSS02 | Managed Service Requests and Incidents | ITIL Incident management, Service request management, Service desk |
| M-COBIT-DSS03 | Managed Problems | ITIL Problem management |
| M-COBIT-DSS06 | Managed Business Process Controls | |
| M-COBIT-MEA01 | Managed Performance and Conformance Monitoring | ITIL Measurement and reporting |
| M-COBIT-MEA02 | Managed System of Internal Control | |
| M-COBIT-MEA03 | Managed Compliance with External Requirements | |
| M-COBIT-MEA04 | Managed Assurance | |

### 1.4 Практики ITIL без отдельной цели COBIT в таблицах выше
| Модуль | Практика ITIL |
|---|---|
| M-ITIL-CI | Continual improvement |
| M-ITIL-KM | Knowledge management (если ведётся отдельно от BAI08) |

Практики ITIL (Version 5) делятся на две группы: general management (12) и product and service management (22). В ITIL 4 те же 34 практики делились на general (14), service management (17) и technical management (3).

## 2. Инфраструктура, платформы и инженерия поставки

Опора: технические практики ITIL ([Deployment Management, Infrastructure and Platform Management, Software Development and Management](https://itsm.tools/34-itil-4-management-practices/); в ITIL 5 они входят в product and service management), цели COBIT 7 из BAI и DSS, [каталог возможностей DORA](https://dora.dev/capabilities/).

| Модуль | Основной источник | Также |
|---|---|---|
| M-ITIL-DM | ITIL Deployment management | DORA Deployment automation, Continuous delivery |
| M-ITIL-IPM | ITIL Infrastructure and platform management | DORA Flexible infrastructure, Platform engineering |
| M-ITIL-SDM | ITIL Software development and management | DORA Code maintainability, Version control, Trunk-based development |
| M-COBIT-BAI03 | COBIT BAI03 Managed Solutions Identification and Build | |
| M-COBIT-BAI04 | COBIT BAI04 Managed Availability and Capacity | ITIL Availability management, Capacity and performance management |
| M-COBIT-BAI06 | COBIT BAI06 Managed IT Changes | ITIL Change enablement; DORA Streamlining change approval |
| M-COBIT-BAI07 | COBIT BAI07 Managed IT Change Acceptance and Transitioning | ITIL Release management, Service validation and testing; DORA Test automation |
| M-COBIT-BAI09 | COBIT BAI09 Managed Assets | ITIL IT asset management |
| M-COBIT-BAI10 | COBIT BAI10 Managed Configuration | ITIL Service configuration management |
| M-COBIT-DSS01 | COBIT DSS01 Managed Operations | ITIL Monitoring and event management; DORA Monitoring and observability |
| M-COBIT-DSS04 | COBIT DSS04 Managed Continuity | ITIL Service continuity management |
| M-DORA-DB | DORA Database change management | |
| M-DORA-CI | DORA Continuous integration | |
| M-DORA-ARCH | DORA Loosely coupled teams | |
| M-ITIL-SD | ITIL Service design | |

## 3. Кибербезопасность и безопасная разработка (AppSec / DevSecOps)

Опора: [NIST CSF 2.0](https://www.nist.gov/cyberframework) (шесть функций, категории), [NIST SSDF 1.1, SP 800-218](https://csrc.nist.gov/projects/ssdf), [OWASP SAMM](https://owaspsamm.org/model/) (пять бизнес-функций, пятнадцать практик), [DevSecOps Assessment Framework](https://github.com/Jet-Security-Team/DevSecOps-Assessment-Framework).

### 3.1 NIST CSF 2.0: категории
| Модуль | Категория |
|---|---|
| M-CSF-GV.OC | Organizational Context |
| M-CSF-GV.RM | Risk Management Strategy |
| M-CSF-GV.RR | Roles, Responsibilities, and Authorities |
| M-CSF-GV.PO | Policy |
| M-CSF-GV.OV | Oversight |
| M-CSF-GV.SC | Cybersecurity Supply Chain Risk Management |
| M-CSF-ID.AM | Asset Management |
| M-CSF-ID.RA | Risk Assessment |
| M-CSF-ID.IM | Improvement |
| M-CSF-PR.AA | Identity Management, Authentication, and Access Control |
| M-CSF-PR.AT | Awareness and Training |
| M-CSF-PR.DS | Data Security |
| M-CSF-PR.PS | Platform Security |
| M-CSF-PR.IR | Technology Infrastructure Resilience |
| M-CSF-DE.CM | Continuous Monitoring |
| M-CSF-DE.AE | Adverse Event Analysis |
| M-CSF-RS.MA | Incident Management |
| M-CSF-RS.AN | Incident Analysis |
| M-CSF-RS.CO | Incident Response Reporting and Communication |
| M-CSF-RS.MI | Incident Mitigation |
| M-CSF-RC.RP | Incident Recovery Plan Execution |
| M-CSF-RC.CO | Incident Recovery Communication |

### 3.2 NIST SSDF 1.1: группы практик
| Группа | Практики |
|---|---|
| PO Prepare the Organization | PO.1–PO.5, включая PO.5 Implement and Maintain Secure Environments for Software Development |
| PS Protect the Software | PS.1 Protect All Forms of Code from Unauthorized Access and Tampering, PS.2, PS.3 |
| PW Produce Well-Secured Software | PW.1, PW.2, PW.4–PW.9, включая PW.6 Configure the Compilation, Interpreter, and Build Processes to Improve Executable Security |
| RV Respond to Vulnerabilities | RV.1 Identify and Confirm Vulnerabilities on an Ongoing Basis, RV.2, RV.3 |

Черновик SSDF 1.2 (SP 800-218 Rev. 1, initial public draft от 17.12.2025) добавляет PO.6 и PS.4; до финальной версии опираемся на 1.1.

### 3.3 OWASP SAMM: практики по бизнес-функциям
| Функция | Практики |
|---|---|
| Governance | Strategy & Metrics, Policy & Compliance, Education & Guidance |
| Design | Threat Assessment, Security Requirements, Secure Architecture |
| Implementation | Secure Build, Secure Deployment, Defect Management |
| Verification | Architecture Assessment, Requirements-driven Testing, Security Testing |
| Operations | Incident Management, Environment Management, Operational Management |

### 3.4 DAF: практики
Названия и коды — из открытого репозитория DAF.

| Домен DAF | Практики |
|---|---|
| Контроль ИБ артефактов, зависимостей и образов | T-ADI-DEP, T-ADI-ART |
| Защита окружения разработки | T-DEV-COMP, **T-DEV-SM (Защита секретов)**, T-DEV-BLD, T-DEV-SCM, T-DEV-SRC, T-DEV-CICD |
| Инструментальный анализ на наличие дефектов ИБ | T-CODE-SPC, T-CODE-SST, T-CODE-SC, T-CODE-IMG, **T-CODE-SECDN (Идентификация секретов)**, T-CODE-DOCKERFS |
| Анализ ПО в режиме runtime — Preprod | T-PREPROD-DAST, T-PREPROD-PENTEST, T-PREPROD-SECTEST, T-PREPROD-VULN, T-PREPROD-MANSEC |
| Защита ПО и инфраструктуры в режиме runtime | **T-PROD-SM (Управление секретами)**, T-PROD-PENTEST, T-PROD-DAST, T-PROD-ACCESS, T-PROD-NETWORK, T-PROD-RUN, T-PROD-VULN, T-PROD-EVENTS |
| Обучение и база знаний | P-EDU-AWR, P-EDU-KB |
| Контроль и формирование требований ИБ к ПО | P-REQ-TM, P-REQ-RD, P-REQ-CR, P-REQ-STDR-App, P-REQ-STDR-Infr |
| Управление ИБ дефектами | P-DEFECT-MNG, P-DEFECT-CNS |
| Оценка эффективности процессов | P-MET-SET, P-MET-EX |
| Функциональные роли | P-ROLE-SC, P-ROLE-RESP |

**Атрибуция DAF.** Лицензия Beer-Ware (Revision 42): уведомление об авторстве сохраняется. Авторы просят сообщить им о публичном использовании фреймворка (Telegram `DevSecOps_Assessment_Framework`, почта `daf@jet.su`). Тексты практик DAF в каталог не копируются, указываются только коды и названия.

## 4. Управление ИИ и внедрение ИИ

Опора: [NIST AI RMF 1.0](https://www.nist.gov/itl/ai-risk-management-framework) (Govern, Map, Measure, Manage), [ISO/IEC 42001:2023](https://www.iso.org/standard/81230.html) (система менеджмента ИИ, 38 контролей приложения A), блок MLSecOps в DAF.

### 4.1 NIST AI RMF 1.0
| Модуль | Функция |
|---|---|
| M-AIRMF-GOVERN | Govern |
| M-AIRMF-MAP | Map |
| M-AIRMF-MEASURE | Measure |
| M-AIRMF-MANAGE | Manage |

09.12.2026 NIST выпустил черновик следующей версии (в новости NIST она названа SI RMF 2.0, преемник AI RMF 1.0); структура из четырёх функций сохранена, комментарии принимаются до 08.02.2027. До финальной версии опираемся на 1.0.

### 4.2 ISO/IEC 42001:2023, приложение A
| Модуль | Группа контролей |
|---|---|
| M-ISO42001-A.2 | Policies related to AI |
| M-ISO42001-A.3 | Internal organization |
| M-ISO42001-A.4 | Resources for AI systems |
| M-ISO42001-A.5 | Assessing impacts of AI systems |
| M-ISO42001-A.6 | AI system life cycle |
| M-ISO42001-A.7 | Data for AI systems |
| M-ISO42001-A.8 | Information for interested parties of AI systems |
| M-ISO42001-A.9 | Use of AI systems |
| M-ISO42001-A.10 | Third-party and customer relationships |

### 4.3 DAF MLSecOps: дополнительные практики
| Модуль | Практика |
|---|---|
| M-DAF-T-MLDATA-DT | Анализ и защита обучающих, валидационных, тестовых данных, баз знаний |
| M-DAF-T-MLMODEL-FILE | Анализ и защита файлов ML-моделей |
| M-DAF-T-MLMODEL-VLN | Анализ ML-моделей на уязвимости |
| M-DAF-T-MLMODEL-ROB | Увеличение робастности ML-моделей |
| M-DAF-T-MLGUARD-VLN | Анализ ML-моделей на уязвимости в PROD среде |
| M-DAF-T-MLGUARD-DEF | Защитные механизмы и ограждения (guardrails) |
| M-DAF-P-MLEDU-KB | Управление базой знаний MLSecOps |
| M-DAF-P-MLROLE-RESP | Разграничение ролей процесса MLSecOps |

## 5. Пилот «Управление секретами»

Модуль пилота: `M-SECRETS` ([описание](processes/security-devsecops/secrets-management/process.md)). Привязка к открытым стандартам:

| Стандарт | Код | Что покрывает |
|---|---|---|
| COBIT 7 | APO13 Managed Security | система управления безопасностью, в которую входит управление секретами |
| COBIT 7 | DSS05 Managed Security Services | операционные сервисы безопасности |
| ITIL 4 / ITIL (Version 5) | Information security management | защита информации, включая аутентификацию |
| NIST CSF 2.0 | PR.AA Identity Management, Authentication, and Access Control | учётные данные пользователей, сервисов и оборудования (PR.AA-01) |
| NIST CSF 2.0 | PR.DS Data Security | защита данных, к которым дают доступ секреты |
| NIST SSDF 1.1 | PO.5, PS.1 | защищённые среды разработки; защита кода от несанкционированного доступа |
| NIST SSDF 1.1 | RV.1 | постоянный поиск уязвимостей, включая найденные секреты |
| DAF | T-DEV-SM, T-PROD-SM, T-CODE-SECDN | защита секретов в разработке, управление секретами в продуктиве, идентификация секретов |

Примечание: в постановке для SSDF указаны `PW.6` / `RV.1`. PW.6 в SSDF 1.1 — «Configure the Compilation, Interpreter, and Build Processes to Improve Executable Security», к секретам он прямо не относится. Для секретов ближе PO.5 и PS.1, поэтому в пилоте указаны они и RV.1.

## 6. Версии стандартов на 24.12.2026

| Стандарт | Актуальная версия | Источник |
|---|---|---|
| ITIL | ITIL (Version 5), поэтапный выпуск в 2026 году; 34 практики с теми же названиями, что в ITIL 4 | [PeopleCert](https://www.peoplecert.org/browse-certifications/it-governance-and-service-management/ITIL-1/itil-5-foundation-version-50-4154), [обзор изменений](https://governancedocs.com/itil-5/) |
| COBIT | COBIT 7, выпущен ISACA 19.11.2026; пять доменов и сорок целей сохранены | [ISACA COBIT](https://www.isaca.org/resources/cobit), [пресс-релиз](https://www.isaca.org/about-us/newsroom/press-releases/2026/isaca-launches-updated-cobit-7-with-enhanced-assessment-model-and-modern-digital-platform) |
| NIST CSF | 2.0 | [NIST CSF](https://www.nist.gov/cyberframework) |
| NIST SSDF | 1.1 (SP 800-218, 2022); 1.2 — черновик | [NIST SSDF](https://csrc.nist.gov/projects/ssdf), [черновик 1.2](https://csrc.nist.gov/pubs/sp/800/218/r1/ipd) |
| NIST AI RMF | 1.0 (2023); черновик следующей версии от 09.12.2026 | [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework), [новость NIST](https://www.nist.gov/news-events/news/2026/12/nist-drafts-updated-super-intelligence-risk-management-framework-seeks) |
| ISO/IEC 42001 | 2023 | [ISO](https://www.iso.org/standard/81230.html) |
| OWASP SAMM | 2.x (последний релиз репозитория модели — v2.2.0) | [OWASP SAMM](https://owaspsamm.org/model/), [релизы](https://github.com/owaspsamm/core/releases) |
| DAF | релиз 2026.12.24 | [релизы DAF](https://github.com/Jet-Security-Team/DevSecOps-Assessment-Framework/releases) |
| DORA | каталог возможностей, без номера версии | [DORA capabilities](https://dora.dev/capabilities/) |

Названия целей COBIT 7 приведены по описаниям структуры COBIT 7, где диапазоны и названия совпадают с COBIT 2019 (APO13 Managed Security, DSS05 Managed Security Services). Сам текст COBIT 7 доступен на платформе ISACA; перед публикацией стоит сверить названия по нему.

## 7. Матрица сквозных модулей и покрытия стандартов

Все 91 позиция и коды открытых стандартов из разделов 1–5 сведены в **33 сквозных модуля** (без дублирования пилота `M-SECRETS`, перенесённого в [`processes/security-devsecops/secrets-management/`](processes/security-devsecops/secrets-management/process.md)):

| Модуль | Раздел | Название | Покрываемые коды стандартов |
|---|---|---|---|
| [`M-IT-GOV`](processes/it-governance-itsm/it-governance-strategy/process.md) | it-governance-itsm | Управление ИТ, стратегия и портфель | COBIT 7 (EDM01, EDM02, EDM04, EDM05); COBIT 7 (APO01, APO02, APO05); ITIL (Version 5) / ITIL 4 (Strategy management, Portfolio management); NIST CSF 2.0 (GV.OC) |
| [`M-EA-INNOV`](processes/it-governance-itsm/enterprise-architecture-innovation/process.md) | it-governance-itsm | Корпоративная архитектура и инновации | COBIT 7 (APO03, APO04); ITIL (Version 5) / ITIL 4 (Architecture management); DORA (Loosely coupled teams) |
| [`M-FIN-VENDOR`](processes/it-governance-itsm/finance-vendors/process.md) | it-governance-itsm | Бюджет, затраты и поставщики | COBIT 7 (APO06, APO10); ITIL (Version 5) / ITIL 4 (Service financial management, Supplier management) |
| [`M-SERVICE-SLA`](processes/it-governance-itsm/service-catalog-sla/process.md) | it-governance-itsm | Каталог услуг, дизайн сервисов и SLA | COBIT 7 (APO08, APO09); ITIL (Version 5) / ITIL 4 (Service level management, Service catalog management, Service design, Relationship management) |
| [`M-REQ-PPM`](processes/it-governance-itsm/requirements-programs-projects/process.md) | it-governance-itsm | Управление требованиями, программами и проектами | COBIT 7 (BAI01, BAI02, BAI11); ITIL (Version 5) / ITIL 4 (Business analysis, Project management) |
| [`M-ORG-KM`](processes/it-governance-itsm/org-change-people-knowledge/process.md) | it-governance-itsm | Организационные изменения, кадры и знания | COBIT 7 (APO07, BAI05, BAI08); ITIL (Version 5) / ITIL 4 (Workforce and talent management, Organizational change management, Knowledge management) |
| [`M-ITSM-IRP`](processes/it-governance-itsm/incidents-requests-problems/process.md) | it-governance-itsm | Инциденты, запросы и управление проблемами | COBIT 7 (DSS02, DSS03); ITIL (Version 5) / ITIL 4 (Incident management, Service request management, Service desk, Problem management) |
| [`M-GRC-AUDIT`](processes/it-governance-itsm/quality-risk-compliance-audit/process.md) | it-governance-itsm | Качество, риски ИТ, соответствие и аудит | COBIT 7 (EDM03, APO11, APO12, DSS06, MEA01, MEA02, MEA03, MEA04); ITIL (Version 5) / ITIL 4 (Risk management, Measurement and reporting, Continual improvement); NIST CSF 2.0 (GV.RM, ID.IM) |
| [`M-DATA-MGT`](processes/it-governance-itsm/data-management/process.md) | it-governance-itsm | Управление данными | COBIT 7 (APO14) |
| [`M-PLATFORM`](processes/infra-platform-delivery/platform-infrastructure/process.md) | infra-platform-delivery | Платформенная инженерия и инфраструктура | ITIL (Version 5) / ITIL 4 (Infrastructure and platform management); DORA (Flexible infrastructure, Platform engineering) |
| [`M-SW-ENG`](processes/infra-platform-delivery/software-engineering/process.md) | infra-platform-delivery | Разработка ПО и инженерные практики | COBIT 7 (BAI03); ITIL (Version 5) / ITIL 4 (Software development and management); DORA (Code maintainability, Version control, Trunk-based development) |
| [`M-CICD`](processes/infra-platform-delivery/cicd-delivery-automation/process.md) | infra-platform-delivery | CI/CD и автоматизация поставки | ITIL (Version 5) / ITIL 4 (Deployment management); DORA (Continuous integration, Test automation, Deployment automation, Continuous delivery) |
| [`M-CHG-REL`](processes/infra-platform-delivery/change-release-management/process.md) | infra-platform-delivery | Управление изменениями и релизами | COBIT 7 (BAI06, BAI07); ITIL (Version 5) / ITIL 4 (Change enablement, Release management, Service validation and testing); DORA (Streamlining change approval) |
| [`M-DB-CHANGE`](processes/infra-platform-delivery/database-change-management/process.md) | infra-platform-delivery | Управление изменениями баз данных | DORA (Database change management); COBIT 7 (BAI06, BAI07) |
| [`M-CMDB-ITAM`](processes/infra-platform-delivery/asset-configuration-management/process.md) | infra-platform-delivery | Управление активами и конфигурациями (ITAM и CMDB) | COBIT 7 (BAI09, BAI10); ITIL (Version 5) / ITIL 4 (IT asset management, Service configuration management); NIST CSF 2.0 (ID.AM) |
| [`M-OPS-OBS`](processes/infra-platform-delivery/operations-observability-capacity/process.md) | infra-platform-delivery | Эксплуатация, наблюдаемость, доступность и мощности | COBIT 7 (DSS01, BAI04); ITIL (Version 5) / ITIL 4 (Monitoring and event management, Availability management, Capacity and performance management); DORA (Monitoring and observability) |
| [`M-CONTINUITY`](processes/infra-platform-delivery/continuity-dr/process.md) | infra-platform-delivery | Непрерывность ИТ-услуг и аварийное восстановление | COBIT 7 (DSS04); ITIL (Version 5) / ITIL 4 (Service continuity management); NIST CSF 2.0 (PR.IR, RC.RP) |
| [`M-SEC-GOV`](processes/security-devsecops/security-governance-risk/process.md) | security-devsecops | Управление ИБ, политики, роли и риски ИБ | COBIT 7 (APO13); ITIL (Version 5) / ITIL 4 (Information security management); NIST CSF 2.0 (GV.OC, GV.RM, GV.RR, GV.PO, GV.OV, ID.RA, ID.IM); NIST SSDF 1.1 (PO.1, PO.2); OWASP SAMM v2.2.0 (Strategy & Metrics, Policy & Compliance); DevSecOps Assessment Framework (P-MET-SET, P-MET-EX, P-ROLE-SC, P-ROLE-RESP) |
| [`M-IAM`](processes/security-devsecops/identity-access-management/process.md) | security-devsecops | Управление идентичностями и доступом (IAM) | NIST CSF 2.0 (PR.AA); COBIT 7 (DSS05); ITIL (Version 5) / ITIL 4 (Information security management); DevSecOps Assessment Framework (T-PROD-ACCESS) |
| [`M-DATA-SEC`](processes/security-devsecops/data-security-cryptography/process.md) | security-devsecops | Безопасность данных и криптография | NIST CSF 2.0 (PR.DS); COBIT 7 (DSS05, APO14); ITIL (Version 5) / ITIL 4 (Information security management) |
| [`M-SUPPLY-CHAIN`](processes/security-devsecops/supply-chain-artifacts/process.md) | security-devsecops | Безопасность цепочки поставок, зависимостей и артефактов | NIST CSF 2.0 (GV.SC); NIST SSDF 1.1 (PO.3, PS.2, PS.3); OWASP SAMM v2.2.0 (Secure Build); DevSecOps Assessment Framework (T-ADI-DEP, T-ADI-ART, T-DEV-BLD, T-DEV-SCM, T-DEV-CICD, T-CODE-IMG, T-CODE-DOCKERFS) |
| [`M-APPSEC`](processes/security-devsecops/secure-development-appsec/process.md) | security-devsecops | Безопасная разработка (AppSec) | NIST SSDF 1.1 (PO.4, PW.1, PW.2, PW.4, PW.5, PW.6, PW.7, PW.8, PW.9); OWASP SAMM v2.2.0 (Threat Assessment, Security Requirements, Secure Architecture, Secure Build, Secure Deployment, Architecture Assessment, Requirements-driven Testing, Security Testing); DevSecOps Assessment Framework (T-DEV-COMP, T-DEV-SRC, T-CODE-SPC, T-CODE-SST, T-CODE-SC, T-PREPROD-DAST, T-PREPROD-PENTEST, T-PREPROD-SECTEST, T-PREPROD-MANSEC, P-REQ-TM, P-REQ-RD, P-REQ-CR, P-REQ-STDR-App, P-REQ-STDR-Infr) |
| [`M-VULN-MGT`](processes/security-devsecops/vulnerability-defect-management/process.md) | security-devsecops | Управление уязвимостями и дефектами ИБ | NIST SSDF 1.1 (RV.1, RV.2, RV.3); OWASP SAMM v2.2.0 (Defect Management); DevSecOps Assessment Framework (T-PREPROD-VULN, T-PROD-VULN, T-PROD-DAST, T-PROD-PENTEST, P-DEFECT-MNG, P-DEFECT-CNS) |
| [`M-RUNTIME-SEC`](processes/security-devsecops/platform-network-runtime-security/process.md) | security-devsecops | Безопасность платформ, сетей и среды исполнения | NIST CSF 2.0 (PR.PS, PR.IR); OWASP SAMM v2.2.0 (Environment Management, Operational Management); DevSecOps Assessment Framework (T-PROD-NETWORK, T-PROD-RUN) |
| [`M-SECOPS-IR`](processes/security-devsecops/secops-monitoring-response/process.md) | security-devsecops | Мониторинг ИБ, реагирование и восстановление | NIST CSF 2.0 (DE.CM, DE.AE, RS.MA, RS.AN, RS.CO, RS.MI, RC.RP, RC.CO); OWASP SAMM v2.2.0 (Incident Management); COBIT 7 (DSS05); DevSecOps Assessment Framework (T-PROD-EVENTS) |
| [`M-SEC-EDU`](processes/security-devsecops/security-awareness-culture/process.md) | security-devsecops | Обучение, осведомлённость и культура ИБ | NIST CSF 2.0 (PR.AT); OWASP SAMM v2.2.0 (Education & Guidance); DevSecOps Assessment Framework (P-EDU-AWR, P-EDU-KB) |
| [`M-AI-GOV`](processes/ai-governance-mlsecops/ai-governance-roles-risk/process.md) | ai-governance-mlsecops | Управление ИИ, политики, роли и риски ИИ | NIST AI RMF 1.0 (GOVERN); ISO/IEC 42001:2023 (A.2, A.3, A.4, A.8); DevSecOps Assessment Framework (P-MLEDU-KB, P-MLROLE-RESP) |
| [`M-AI-MAP`](processes/ai-governance-mlsecops/ai-impact-mapping/process.md) | ai-governance-mlsecops | Картирование и оценка воздействия систем ИИ | NIST AI RMF 1.0 (MAP); ISO/IEC 42001:2023 (A.5) |
| [`M-AI-DATA`](processes/ai-governance-mlsecops/ai-data-knowledge/process.md) | ai-governance-mlsecops | Данные и базы знаний для систем ИИ | ISO/IEC 42001:2023 (A.7); DevSecOps Assessment Framework (T-MLDATA-DT) |
| [`M-AI-MLSECOPS`](processes/ai-governance-mlsecops/ai-lifecycle-evals-mlsecops/process.md) | ai-governance-mlsecops | Жизненный цикл моделей ИИ, evals и MLSecOps | NIST AI RMF 1.0 (MEASURE); ISO/IEC 42001:2023 (A.6); DevSecOps Assessment Framework (T-MLMODEL-FILE, T-MLMODEL-VLN, T-MLMODEL-ROB) |
| [`M-AI-GUARD`](processes/ai-governance-mlsecops/ai-runtime-guardrails/process.md) | ai-governance-mlsecops | Защита ИИ в эксплуатации, guardrails и мониторинг | NIST AI RMF 1.0 (MANAGE); ISO/IEC 42001:2023 (A.9); DevSecOps Assessment Framework (T-MLGUARD-VLN, T-MLGUARD-DEF) |
| [`M-AI-VENDOR`](processes/ai-governance-mlsecops/ai-third-party-providers/process.md) | ai-governance-mlsecops | Внешние ИИ-провайдеры и третьи стороны | ISO/IEC 42001:2023 (A.10); NIST AI RMF 1.0 (GOVERN, MANAGE) |
| [`M-SECRETS`](processes/security-devsecops/secrets-management/process.md) | security-devsecops | Управление секретами | COBIT 7 (APO13, DSS05); ITIL 5 (Information security management); NIST CSF 2.0 (PR.AA, PR.DS); NIST SSDF 1.1 (PO.5, PS.1, RV.1); DAF (T-DEV-SM, T-PROD-SM, T-CODE-SECDN) |

# AVRORA AI AGENT

**Autonomous multi-agent work / Автономная команда нейросетей**

Максимально доступное количество нейросетей. Непрерывное выполнение заданий. Расходы строго $0.

Maximum access to available AI models. Continuous task execution. Strictly zero spending.

## Назначение / Purpose

Автономное выполнение заданий: планирование, исследования, разработка программ, компиляция, испытания и исправление дефектов. / Autonomous task planning, research, software development, compilation, testing and correction.

## Архитектура / Architecture

- **ATLAS** — оркестрация команды, распределение ролей, заданий и ресурсов / specialist-team orchestration and resource allocation.
- **Hermes** — агентное ядро / agent execution core.
- **Hindsight + PostgreSQL** — долговременная память и восстановление состояния / persistent memory and task recovery.
- **Model Router** — подбор и переключение доступных моделей / model selection and failover.
- **Harness² + LoRA** — исследуемые механизмы улучшения стратегий и эффективности моделей / planned strategy and model optimization.
- **SMART SKILLS** — проверяемые навыки / controlled reusable skills.
- **Cosmic Glass + AVRORA SECURITY** — интерфейс и защита / shared interface and security principles.

```mermaid
flowchart TD
 U["Owner / Cosmic Glass"] --> A["ATLAS"]
 A --> S["SECURITY / Financial Guard"]
 S --> H["Hermes"]
 H --> M["Model Router"]
 M --> L["Local CPU / GPU"]
 M --> R["Approved remote AI"]
 H --> P["Hindsight / PostgreSQL"]
 A --> P
 H --> K["SMART SKILLS"]
 A --> O["Harness² / LoRA optimization"]
 O --> P
```

**Статус / Status:** производственная интеграция и испытания; схема отражает целевую архитектуру, а не завершённую приёмку. / Integration and testing; this is the intended architecture, not a verified production release.

Скриншоты будут добавлены после получения. / Screenshots pending.


[← AVRORA / Главная страница](../README.md)

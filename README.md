# Aqua Reminder

**Android • Kotlin • Jetpack Compose • Persistência local • Alarmes**

Um aplicativo Android para lembretes de rotina e acompanhamento diário do consumo de água, pensado para tablets e uso offline. Este repositório apresenta um estudo de caso do projeto, suas decisões técnicas e os cenários de validação documentados.

<p align="center">
  <img src="./assets/concept.png" width="100%" alt="Mockup ilustrativo com dados fictícios: painel de água, próximos lembretes e resposta a um alerta.">
</p>

> Ilustração de portfólio com dados fictícios, não uma captura de tela do aplicativo. O código original, os dados do aplicativo e os binários não estão incluídos.

## O desafio

Criar uma experiência simples de registro da rotina diária, com lembretes configuráveis, histórico persistente e resposta aos alarmes mesmo quando o usuário está fora da tela principal. A interface precisa lidar com mudanças de agenda, permissões do Android e estados diferentes de um alerta, sem exigir conexão com um servidor.

## Funcionalidades

| Recurso | Comportamento |
|---|---|
| **Água hoje** | Registro por atalhos de 250 mL e 500 mL ou volume personalizado; possibilidade de desfazer a última entrada. |
| **Agenda** | Horários individuais e intervalos automáticos combináveis com dias ativos, sem duplicação de horários coincidentes. |
| **Alertas** | Notificação e sobreposição, quando permitida, com áudio e ações compartilhadas. |
| **Registro diário** | Contador, histórico e correção de registros. |
| **Interface** | Mascote animado, feedback visual e alternativa de movimento reduzido. |

## Arquitetura

```mermaid
flowchart LR
  UI["Interface — Jetpack Compose"] --> Agenda["Planejamento da agenda"]
  UI <--> Local["Room — registros e ocorrências"]
  UI <--> Prefs["DataStore — preferências"]
  Agenda --> Scheduler["Agendador"]
  Prefs --> Agenda
  Scheduler --> AM["Android AlarmManager"]
  AM --> Alert["Serviço de alerta"]
  Alert --> N["Notificação"]
  Alert --> O["Sobreposição autorizada"]
  N --> A["Resposta ao alerta"]
  O --> A
  A --> Local
  A --> Scheduler
  R["Replanejamento do sistema"] --> Scheduler
```

**Decisões técnicas**

- **Kotlin + Jetpack Compose:** interface reativa e painel diário que acompanha mudanças nos registros.
- **Room:** histórico e lançamentos de água em armazenamento local, sem depender de rede.
- **DataStore:** preferências de agenda, aparência e alertas.
- **AlarmManager:** agendamento da próxima ocorrência, com fallback quando o alarme exato não é autorizado.
- **Deduplicação e estado:** uma mesma ocorrência não deve gerar avisos duplicados; a resposta deve corresponder ao alerta atual.
- **Fuso local:** o cálculo diário utiliza os limites do dia na hora local; a agenda é replanejada após alterações relevantes do sistema.
- **Acessibilidade:** alternativa visual sem movimento quando a redução de animações está ativa.

## Fluxo de demonstração

1. Configurar um novo horário de lembrete.
2. Acompanhar a próxima ocorrência na tela inicial.
3. Ao disparar, confirmar, adiar ou dispensar o aviso.
4. Registrar 250 mL e 500 mL, visualizar 750 mL e desfazer a adição de 500 mL.
5. Reabrir o app para conferir a persistência do histórico.

## Qualidade e validação

A documentação do projeto original registra os seguintes cenários. Nenhum teste foi reexecutado para produzir este showcase.

| Cenário | Evidência |
|---|---|
| Planejamento da agenda, dias ativos, próximos horários e deduplicação | Seis casos unitários documentados. |
| Cadastro de horários, sobreposição, notificação e resposta ao alerta de teste | Conferência registrada em emulador (v1.2.0). |
| Atualização de v1.2.0 para v1.3.0 com preservação de uma visita | Conferência registrada em emulador. |
| Soma de água, desfazer, entrada de 333 mL e persistência após reabrir | Conferência registrada em emulador (v1.3.0). |

**Checklist para homologação em tablet físico, ainda sem resultado confirmado neste portfólio:**

- [ ] Alarme real em repouso e tela bloqueada; verificar horário previsto, som e aviso.
- [ ] Permissões de notificação e sobreposição concedidas e negadas.
- [ ] Reinício, atualização, mudança de hora e fuso.
- [ ] Confirmação, adiamento e dispensa em disparos separados, sem duplicar registros.
- [ ] Limites do dia, histórico, retrato/paisagem e fontes ampliadas.

## Evolução

A versão documentada **1.3.0** adiciona o painel de hidratação, melhora a edição de horários e inclui migração do armazenamento para manter visitas e ocorrências existentes. A versão foi conferida em emulador, mas disponibilidade em lojas de aplicativos e funcionamento integral em aparelho real não estão confirmados neste showcase.

## Stack

| Desenvolvimento | Dados | Plataforma |
| --- | --- | --- |
| Kotlin, Jetpack Compose | Room, DataStore | Android, AlarmManager, Gradle |

---

**English summary:** Aqua Reminder is an offline Android tablet-oriented reminder and water-tracking app. This portfolio case study highlights Kotlin, Jetpack Compose, local persistence with Room and DataStore, scheduling with Android AlarmManager, reminder state management, and documented emulator verification. Original source code, APKs, credentials and personal data are not included. Real-device validation remains a separate step.

# 02 — Mapa de competências e ordem de estudo

**Referência normativa:** [guia oficial MD-102 — objetivos de 27/10/2026](https://learn.microsoft.com/pt-br/credentials/certifications/resources/study-guides/md-102). Este é um mapa operacional, não transcrição exaustiva do edital. Conferir cada subtópico na fonte oficial.

## Sequência pedagógica (dependências)
| Ordem | Tema | Domínio | Domínio demonstrado quando… |
| --- | --- | --- | --- |
| 1 | Microsoft Entra ID: registro, join, grupos dinâmicos e licenças | Infra | diferencia cenários e decide tipo correto de associação |
| 2 | Intune: enrollment Windows, Android, iOS/iPadOS e macOS; restrições e diagnóstico | Infra | explica pré-requisitos, caminhos e falhas de registro |
| 3 | RBAC, scope tags, multi-admin approval, compliance e Conditional Access | Infra | separa autorização, conformidade e acesso |
| 4 | Perfis de configuração: Settings Catalog, ADMX, GPO Analytics, filtros, especialidades | Gestão | cria ou desenha atribuições e encontra conflitos |
| 5 | Windows Autopilot, ESP, provisionamento, Windows 365, Windows 11 | Gestão | escolhe estratégia adequada e explica ciclo de implantação |
| 6 | Intune Suite: EPM, Enterprise App Catalog, Remote Help, Cloud PKI, Tunnel MAM, Advanced Analytics | Gestão | associa função, licenciamento, pré-requisito e caso de uso |
| 7 | Ações remotas, diagnósticos, consultas KQL, BitLocker/LAPS | Gestão | determina ação segura e evidencia resultados |
| 8 | Publicação de Win32, Microsoft 365 Apps, lojas, MAM, proteção e configuração de apps | Aplicativos | monta políticas de implantação, proteção e atribuição |
| 9 | Defender, antivírus, firewall, criptografia, ASR, baselines e atualizações | Segurança | decide proteção, anéis e recuperação |
| 10 | PowerShell, Microsoft Graph, Security Copilot agents, relatórios, Endpoint Analytics e Remediations | Otimização | especifica ou implementa automação e mensura melhoria |

## Cobertura por domínio
### A — Infraestrutura (20–25%)
- [ ] Microsoft Entra: registrado vs ingressado, grupos estáticos/dinâmicos.
- [ ] Enrollment: Windows automático; Android Enterprise (tipos e restrições); Apple Business Manager; Samsung Knox/Google zero-touch; diagnóstico.
- [ ] Intune RBAC, funções personalizadas, scope tags e aprovações administrativas múltiplas.
- [ ] Compliance, Conditional Access e relação entre políticas.

### B — Gestão e manutenção (25–30%)
- [ ] Autopilot: métodos e cenários, ESP, nomenclatura, pacotes de provisionamento.
- [ ] Windows 11: atualização e gerenciamento; Windows 365 Cloud PC.
- [ ] Perfis para Windows, Android, iOS/iPadOS, macOS e dispositivos especializados; filtros, ADMX, GPO Analytics.
- [ ] Intune Suite: EPM, Enterprise App Catalog, Remote Help, Cloud PKI, Tunnel for MAM, Advanced Analytics.
- [ ] Remotos: sincronização, reinício, retire/wipe, operações em lote, chaves BitLocker, senhas locais, Defender updates, KQL, coleta de diagnósticos.

### C — Proteção (15–20%)
- [ ] AV, BitLocker, firewall, Attack Surface Reduction e Zero Trust.
- [ ] Baselines e integração com Microsoft Defender for Endpoint; provisionamento de dispositivos.
- [ ] Windows Hello for Business / LAPS (confirmar posição exata na edição do guia).
- [ ] Planejamento e gestão de atualizações Windows e multiplataforma, anéis, FOTA e Delivery Optimization.

### D — Aplicativos (15–20%)
- [ ] Preparar, empacotar, atribuir, atualizar e diagnosticar Win32 e Microsoft 365 Apps.
- [ ] Office Deployment Tool / Office Customization Tool; políticas do Office; lojas por plataforma.
- [ ] MAM/app protection, Conditional Access para apps e app configuration.

### E — Automação, monitoramento e relatórios (10–15%)
- [ ] PowerShell e Microsoft Graph; compliance estendida por scripts.
- [ ] Security Copilot agents em Intune: investigação, desempenho e recomendações (com atenção à disponibilidade).
- [ ] Relatórios, filtros, workbooks, dashboards, exportação e alertas.
- [ ] Endpoint Analytics: desempenho, confiabilidade e experiência.
- [ ] Remediations: detectar, corrigir, agendar e validar; tenant health/message center.

**Observação:** a distribuição por domínio e algumas classificações específicas evoluem; a fonte oficial tem precedência sobre esta lista, inclusive para Windows Hello, LAPS e atualizações.

## Prioridades
- **Alta frequência de exercícios:** enrollment, compliance/Conditional Access, perfis, Autopilot, apps, endpoint security.
- **Cobertura obrigatória, mesmo sem licença de laboratório:** Intune Suite, Windows 365, Apple/Android corporativos, agentes Security Copilot.
- **Diferencial operacional:** PowerShell, Graph, KQL, diagnóstico de conflitos, relatórios e automação.

Não excluir objetivos por aparente dificuldade ou pelo menor peso de seu domínio.

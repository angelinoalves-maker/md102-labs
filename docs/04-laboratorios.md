# 04 — Laboratórios orientados por competência

Cada LAB deve gerar registro em `progresso/` ou em um arquivo próprio: **data, pré-requisitos, licença, cenário, passos, resultado esperado, resultado real, erro, causa, correção, captura sanitizada, domínio, status**. Nunca publicar IDs de tenant, tokens, credenciais, e-mails privados, chaves BitLocker ou informações de trabalho.

| Código | Cenário | Evidência de sucesso |
| --- | --- | --- |
| LAB-01 | Associar dispositivo Windows ao Entra e inscrever no Intune (se licença permitir) | status de join/enrollment e razão da escolha |
| LAB-02 | Criar grupo dinâmico, papel RBAC e delimitação por scope tags | escopo explicado e teste seguro |
| LAB-03 | Compliance + Conditional Access em **modo report-only primeiro** | política, atribuição e fluxo de avaliação sem bloqueio acidental |
| LAB-04 | Aplicar perfil via Settings Catalog e regra de filtro | resultado verificado; conflito simulado ou diagnosticado |
| LAB-05 | Fluxo de Autopilot + ESP | perfil e sequência de provisionamento ou roteiro validado na documentação |
| LAB-06 | Diagnóstico de endpoint: sync/logs, ações remotas e KQL | causa raiz e ação segura documentadas |
| LAB-07 | Empacotar aplicativo Win32 e regra de detecção | teste de instalação, desinstalação e falha |
| LAB-08 | MAM/App Protection + app configuration | comparar dados gerenciados vs pessoais por cenário |
| LAB-09 | Defender/AV, firewall, BitLocker/ASR | configuração, métricas e plano de reversão |
| LAB-10 | Update rings, feature/quality update e Delivery Optimization | calendário, grupos piloto e mitigação |
| LAB-11 | Consulta de dispositivos com Microsoft Graph ou PowerShell | script de **somente leitura**, resultado sanitizado e tratamento de erros |
| LAB-12 | Relatório/Endpoint Analytics/Remediations | detectar problema, propor ou executar correção e medir novamente |

## Procedimento padrão
1. **Antes:** definir hipótese e critérios de êxito, tenant isolado, licença, custos e reversão.
2. **Executar:** registrar ações resumidas; usar usuários/dispositivos fictícios.
3. **Validar:** comparar esperado vs observado e repetir sem tutorial.
4. **Explicar:** por que esta ferramenta? Que alternativas falham? O que fazer se der erro?
5. **Revisar:** abrir atividade de repetição D+1, D+3, D+7, D+14.

## Sem infraestrutura/licença
Marcar `SIMULADO_DOCUMENTADO` e produzir: diagrama, passos de interface/documentação, justificativa, falhas esperadas, licenças necessárias e rollback. **Não marcar como executado.**

## Segurança
Ações como wipe/retire, rotação de chave e alterações em Conditional Access ficam restritas a **dispositivos e contas de teste autorizados**; não executar na infraestrutura corporativa. Evitar lockout com exclusões administrativas de emergência devidamente projetadas.

# 06 — Ambiente de laboratório, pré-requisitos e limites

## Planejamento
- Preferir **tenant de testes separado** e dispositivos/VMs próprios; nunca reutilizar dados ou contas do trabalho.
- Revisar documentação oficial de testes, políticas de elegibilidade, limites de licença, cartão/assinatura e eventual cobrança **antes de ativar** qualquer serviço.
- Microsoft Intune, Entra ID, Windows 365, Defender for Endpoint, Intune Suite, Security Copilot e funcionalidades de enrollment Apple/Android podem exigir **licenças distintas, configurações, dispositivos reais e/ou custos**. Não pressupor que todos sejam gratuitos ou acessíveis no trial.
- Registrar em cada LAB `EXECUTADO`, `SIMULADO_DOCUMENTADO`, `BLOQUEADO_POR_LICENCA` ou `PENDENTE`.

## Componentes recomendados (conforme disponibilidade)
1. Windows 11 de laboratório, preferencialmente em VM isolada.
2. Tenant Microsoft 365/Entra de teste e Intune habilitado mediante verificação de condições.
3. Conta administrativa de laboratório separada de conta cotidiana; conta padrão para testes.
4. PowerShell e módulo/SDK Microsoft Graph em máquina de teste; permissões mínimas.
5. Dispositivo Android opcional **sem dados pessoais** para enrollment; Apple apenas se houver acesso legítimo a recursos necessários.
6. Planilha ou Markdown com baseline de resultados e custos (incluindo zero quando realmente confirmado).

## Práticas seguras
- Nunca versionar `.env`, segredos, identificadores de dispositivos, dumps de logs pessoais, certificados/chaves ou tokens.
- Não executar wipe, reset ou gerenciamento corporativo em dispositivo de uso pessoal sem backup e autorização consciente.
- Conditional Access: testar inicialmente em modo relatório, com exclusões de emergência e conta de recuperação de teste.
- Desativar serviços de teste que possam gerar cobrança e revisar consumo.
- Usar diagramas e casos fictícios quando licença ou hardware inviabilizar prática.

## Checklist de preparação
- [ ] Ambiente separado de produção
- [ ] Custos/licenças conferidos
- [ ] Backup e rollback documentados
- [ ] Identidades de teste criadas
- [ ] Sem dados privados no GitHub
- [ ] Objetivos oficiais conferidos no dia da implantação

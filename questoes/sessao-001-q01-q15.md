# Banco de questões autorais — sessão 001 (Q01–Q15)

> Registro de questões criadas neste chat, não questões oficiais nem extraídas da prova Microsoft. Data do registro: 2026-12-21. Gabaritos comentados e ressalvas técnicas refletem o que foi apresentado na conversa, com correções de precisão. **Questões 12, 14 e 15 requerem reformulação antes de serem usadas em simulado de pontuação.**

## Resumo
- 15 questões apresentadas; 14 respondidas e 1 pendente (Q15).
- Respostas totalmente corretas: 8/14 (Q01, Q02, Q03, Q07, Q08, Q09, Q10, Q11).
- Correção por item (sem extrapolar para pontuação 700 da Microsoft). Para a associação Q13, somente correspondência integral conta como acerto.

| ID | Assunto | Resposta do aluno | Gabarito didático | Resultado |
|---|---|---|---|---|
| Q01 | Autopilot para notebooks remotos | B | B | Acerto |
| Q02 | BitLocker e acesso ao Exchange | B | B | Acerto |
| Q03 | Padrões de segurança recomendados | B | B | Acerto |
| Q04 | Proteção de dados sem inscrição MDM | A | C | Erro |
| Q05 | Anéis de atualização | D | B | Erro |
| Q06 | Acesso ao SharePoint e MFA por localização | C | B | Erro |
| Q07 | Integração de risco do Defender | A | A | Acerto |
| Q08 | Manter versão do Windows | B | B | Acerto |
| Q09 | MAM em Android e iOS | C | C | Acerto |
| Q10 | Estudo de caso: Teams e convidados | B | B | Acerto |
| Q11 | Wi-Fi e certificados — escolha duas | A e C | A e C | Acerto |
| Q12 | Risco de dispositivo e políticas de acesso — escolha duas | A e B | A e C | Erro |
| Q13 | Associação de responsabilidades | 1-B; 2-A; 3-C | 1-C; 2-B; 3-A | Erro |
| Q14 | Compliance, acesso e dispositivos pessoais — escolha duas | B e D | A e B | Erro |
| Q15 | Autopilot e Enrollment Status Page — escolha duas | PENDENTE | A e C (gabarito proposto; não respondida) | Pendente |

---

## Q01 — Autopilot para notebooks remotos

**Tipo:** Escolha única  
**Enunciado:** Uma empresa possui computadores Windows 11 recém-adquiridos para funcionários remotos. O usuário recebe o notebook em casa, a TI não deve configurar o equipamento manualmente, o computador ingressa no Microsoft Entra ID e aplicativos e políticas são aplicados após login. Qual solução atende melhor?

- **A)** Windows Deployment Services (WDS)
- **B)** Windows Autopilot
- **C)** Group Policy
- **D)** Microsoft Configuration Manager (SCCM)

**Gabarito:** B  
**Resposta registrada:** B  
**Status:** Correta

**Explicação e limites:** O Autopilot configura a experiência de provisionamento (OOBE) e, integrado ao Entra ID e Intune, permite a preparação de dispositivos remotos. Licenças, registro do dispositivo e configuração de inscrição automática devem estar corretos.

---

## Q02 — BitLocker e acesso ao Exchange

**Tipo:** Escolha única  
**Enunciado:** Empresa usa Microsoft Intune e Microsoft Entra ID. Apenas dispositivos criptografados com BitLocker podem acessar o Exchange Online. O que configurar?

- **A)** Configuration Profile apenas
- **B)** Compliance Policy + Conditional Access
- **C)** Update Ring
- **D)** Administrative Templates

**Gabarito:** B  
**Resposta registrada:** B  
**Status:** Correta

**Explicação e limites:** Política de conformidade avalia a criptografia; acesso condicional exige dispositivo em conformidade para acessar o Exchange. Configuração de BitLocker é uma etapa distinta.

---

## Q03 — Padrões de segurança recomendados

**Tipo:** Escolha única  
**Enunciado:** Empresa usa Intune para Windows 11. Administrador precisa aplicar configurações de segurança recomendadas pela Microsoft rapidamente, minimizando esforço administrativo. Qual recurso?

- **A)** Compliance Policies
- **B)** Security Baselines
- **C)** Windows Autopilot
- **D)** Update Rings

**Gabarito:** B  
**Resposta registrada:** B  
**Status:** Correta

**Explicação e limites:** Security Baselines fornecem conjuntos de configurações recomendadas, que devem ser revisadas e testadas antes da implantação.

---

## Q04 — Proteção de dados sem inscrição MDM

**Tipo:** Escolha única  
**Enunciado:** Funcionários acessam Microsoft 365 em dispositivos pessoais que NÃO devem ser registrados no Intune; proteger dados corporativos e impedir copiar/colar para apps pessoais. Melhor solução?

- **A)** Device Compliance Policies
- **B)** Windows Autopilot
- **C)** App Protection Policies (MAM)
- **D)** Group Policy

**Gabarito:** C  
**Resposta registrada:** A  
**Status:** Incorreta

**Explicação e limites:** MAM com políticas de proteção de aplicativo protege dados em apps compatíveis sem exigir inscrição MDM (em plataformas e aplicativos suportados). Compliance de dispositivo exige gerenciamento adequado do dispositivo.

---

## Q05 — Anéis de atualização

**Tipo:** Escolha única  
**Enunciado:** Computadores Windows 11 gerenciados pelo Intune devem receber atualizações de qualidade automaticamente, adiar atualizações de recurso por 30 dias e respeitar horários ativos. Qual recurso?

- **A)** Feature Update Policy
- **B)** Update Rings for Windows 10 and later
- **C)** Compliance Policy
- **D)** Windows Autopilot

**Gabarito:** B  
**Resposta registrada:** D  
**Status:** Incorreta

**Explicação e limites:** Update Rings gerenciam adiamentos, instalação, reinícios e experiência de atualização. Políticas específicas de Feature Updates servem para fixar/selecionar uma versão-alvo.

---

## Q06 — Acesso ao SharePoint e MFA por localização

**Tipo:** Escolha única  
**Enunciado:** Permitir acesso ao SharePoint Online apenas a dispositivos corporativos, bloquear pessoais e exigir MFA para usuários fora da rede corporativa. Qual solução central?

- **A)** Compliance Policies apenas
- **B)** Conditional Access Policies
- **C)** Security Baselines
- **D)** Administrative Templates

**Gabarito:** B  
**Resposta registrada:** C  
**Status:** Incorreta

**Explicação e limites:** Conditional Access avalia contexto de acesso (usuário, aplicativo, local, estado/identidade do dispositivo) e aplica controles. Exigir que o dispositivo seja corporativo pode requerer filtros/atributos ou políticas adequadas de dispositivo, não apenas requisito genérico de compliant; localização confiável não equivale automaticamente a 'sem MFA'.

---

## Q07 — Integração de risco do Defender

**Tipo:** Escolha única  
**Enunciado:** Empresa usa Intune e Defender for Endpoint; deseja identificar dispositivos comprometidos, atribuir risco e usar esse risco nas políticas de acesso. O que configurar?

- **A)** Device Compliance Policies com integração do Defender for Endpoint
- **B)** Security Baselines
- **C)** Windows Autopilot
- **D)** App Protection Policies

**Gabarito:** A  
**Resposta registrada:** A  
**Status:** Correta

**Explicação e limites:** Defender for Endpoint fornece avaliação de risco do dispositivo; a integração com o Intune e as políticas de conformidade consomem esse sinal. Conditional Access pode exigir conformidade para proteger aplicativos.

---

## Q08 — Manter versão do Windows

**Tipo:** Escolha única  
**Enunciado:** Computadores Windows 11 gerenciados pelo Intune devem permanecer na versão Windows 11 23H2, sem passar automaticamente para versões posteriores, mas devem continuar recebendo atualizações de segurança. Qual solução?

- **A)** Update Rings
- **B)** Feature Update Policy
- **C)** Quality Update Policy
- **D)** Security Baseline

**Gabarito:** B  
**Resposta registrada:** B  
**Status:** Correta

**Explicação e limites:** Feature Update Policy define a versão de recurso de destino; Quality Updates são administradas separadamente. Atenção: em dezembro de 2026 a versão 23H2 não é apropriada como alvo geral de segurança em todas as edições devido ao ciclo de suporte — caso histórico ilustrativo, verificar a versão ainda suportada no seu ambiente.

---

## Q09 — MAM em Android e iOS

**Tipo:** Escolha única  
**Enunciado:** Proteger dados corporativos em Android/iOS pessoais, impedir que arquivos corporativos sejam salvos em armazenamento pessoal, sem exigir registro MDM completo. Melhor solução?

- **A)** Device Configuration Profiles
- **B)** Device Compliance Policies
- **C)** App Protection Policies
- **D)** Windows Autopilot

**Gabarito:** C  
**Resposta registrada:** C  
**Status:** Correta

**Explicação e limites:** Em aplicativos móveis compatíveis, políticas de proteção de aplicativos (MAM) restringem a transferência e armazenamento de dados corporativos sem enrollment MDM obrigatório.

---

## Q10 — Estudo de caso: Teams e convidados

**Tipo:** Escolha única  
**Enunciado:** Empresa tem Entra ID, Intune, Windows 11 corporativo: apenas compliant no Teams; bloquear dispositivos com risco HIGH do Defender; guests sempre com MFA; internos na rede corporativa não devem receber MFA. Melhor solução central?

- **A)** Security Baselines + Update Rings
- **B)** Conditional Access Policies integradas ao Intune e Defender for Endpoint
- **C)** Configuration Profiles + Compliance Policies apenas
- **D)** Windows Autopilot + Administrative Templates

**Gabarito:** B  
**Resposta registrada:** B  
**Status:** Correta

**Explicação e limites:** A arquitetura combina avaliação de risco no Defender, conformidade no Intune e políticas específicas de Conditional Access para recursos e convidados. Regras de MFA e exclusões por rede exigem desenho cuidadoso; named locations não desativam MFA universalmente, e requisitos de MFA mandatórios podem prevalecer.

---

## Q11 — Wi-Fi e certificados — escolha duas

**Tipo:** Múltipla seleção (duas respostas)  
**Enunciado:** Empresa usa Intune para dispositivos Windows 11 corporativos. Precisa distribuir certificados digitais, configurar Wi-Fi corporativo automaticamente e evitar intervenção manual. Escolha DUAS.

- **A)** Criar um Configuration Profile de Wi-Fi
- **B)** Configurar App Protection Policies
- **C)** Implantar certificados usando PKCS ou SCEP
- **D)** Criar Compliance Policies apenas
- **E)** Configurar Windows Autopilot

**Gabarito:** A e C  
**Resposta registrada:** A e C  
**Status:** Correta

**Explicação e limites:** O perfil Wi-Fi fornece SSID/autenticação e referencia os certificados necessários; perfis PKCS/SCEP entregam certificados, dependendo da infraestrutura de PKI e dos pré-requisitos de conector/CA.

---

## Q12 — Risco de dispositivo e políticas de acesso — escolha duas

**Tipo:** Múltipla seleção (duas respostas)  
**Enunciado:** Empresa tem Windows 11 no Intune e deseja bloquear dispositivos HIGH risk pelo Defender for Endpoint, exigir MFA para MEDIUM risk e permitir LOW risk. Quais tecnologias usar? Escolha DUAS.

- **A)** Conditional Access
- **B)** Security Baselines
- **C)** Defender for Endpoint integration
- **D)** Windows Update Rings
- **E)** Administrative Templates

**Gabarito:** A e C  
**Resposta registrada:** A e B  
**Status:** Incorreta

**Explicação e limites:** Defender for Endpoint detecta e classifica risco do DISPOSITIVO. Intune e Conditional Access podem bloquear dispositivos de risco por não conformidade. RESSALVA: a questão original é tecnicamente imprecisa ao sugerir MFA em função direta de MEDIUM device risk. Políticas de CA baseadas no risco do usuário/login são diferentes de device risk. Para esse nível de granularidade seria necessário redesenhar critérios/regras e explicitar as capacidades disponíveis; não memorizar a questão como mecanismo nativo literal.

---

## Q13 — Associação de responsabilidades

**Tipo:** Associação  
**Enunciado:** Associe: 1. Impedir copiar/colar dados corporativos para apps pessoais; 2. Verificar BitLocker; 3. Aplicar configurações padrão de segurança recomendadas pela Microsoft. Opções: A) Security Baselines; B) Compliance Policies; C) App Protection Policies.

- A) Security Baselines
- B) Compliance Policies
- C) App Protection Policies

**Gabarito:** 1-C; 2-B; 3-A  
**Resposta registrada:** 1-B; 2-A; 3-C  
**Status:** Incorreta

**Explicação e limites:** MAM restringe dados nos aplicativos suportados; Compliance verifica estado/criptografia do dispositivo; Baselines distribuem configurações recomendadas. É uma associação, não múltipla escolha simples.

---

## Q14 — Compliance, acesso e dispositivos pessoais — escolha duas

**Tipo:** Múltipla seleção (duas respostas)  
**Enunciado:** Windows 11 gerenciados pelo Intune: permitir somente dispositivos compliant no Microsoft 365, bloquear dispositivos pessoais e aplicar políticas por identidade. Quais soluções? Escolha DUAS.

- **A)** Conditional Access
- **B)** Compliance Policies
- **C)** Security Baselines
- **D)** App Protection Policies
- **E)** Windows Autopilot

**Gabarito:** A e B  
**Resposta registrada:** B e D  
**Status:** Incorreta

**Explicação e limites:** Intune Compliance sinaliza estado; Conditional Access aplica as restrições de acesso por usuário/app/dispositivo. RESSALVA: bloquear pessoais não se resolve necessariamente apenas por exigir compliance, pois um dispositivo pessoal também pode ser inscrito e compliant. Precisam ser definidos filtros/atributos de propriedade, restrições de inscrição ou outros controles apropriados.

---

## Q15 — Autopilot e Enrollment Status Page — escolha duas

**Tipo:** Múltipla seleção (duas respostas)  
**Enunciado:** Empresa usa Microsoft Intune e Windows Autopilot. Precisa configurar novos dispositivos automaticamente, impedir criação de contas locais no setup, ingressar no Entra ID e instalar aplicativos corporativos automaticamente. Quais recursos? Escolha DUAS.

- **A)** Windows Autopilot Deployment Profile
- **B)** Device Compliance Policies
- **C)** Enrollment Status Page (ESP)
- **D)** Security Baselines
- **E)** App Protection Policies

**Gabarito:** A e C (gabarito proposto; não respondida)  
**Resposta registrada:** PENDENTE  
**Status:** Aguardando resposta

**Explicação e limites:** Perfil Autopilot configura o fluxo OOBE e ingresso. ESP pode mostrar progresso/bloquear uso até instalações obrigatórias específicas. Implantação automática de apps exige também atribuições de aplicativos no Intune; portanto A+C sozinhos não implementam todos os requisitos. Questão simplificada, revisar antes de usar como item classificatório.

---

## Notas de qualidade

1. Os itens foram criados para treino, não devem ser interpretados como conteúdo confidencial ou previsão das questões reais.
2. O desempenho em 14 itens didáticos, muitos introdutórios, não permite estimar a nota da prova MD-102 nem chance de aprovação.
3. Antes de reaplicar, verificar guias oficiais e licenciamento: [guia MD-102](https://learn.microsoft.com/pt-br/credentials/certifications/resources/study-guides/md-102), [Intune](https://learn.microsoft.com/en-us/intune/intune-service/), [Conditional Access](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview).
4. Q15 foi apresentada e **não respondida**; seu gabarito aqui é apenas proposta pedagógica, não resultado de avaliação.

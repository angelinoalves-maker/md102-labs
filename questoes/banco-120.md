# MD-102 — banco autoral (120 questões)

Versão 1.0 — 21/12/2026. Base: [guia oficial de 27/10/2026](https://learn.microsoft.com/pt-br/credentials/certifications/resources/study-guides/md-102). Material independente, não oficial, produzido para estudo; não contém dumps. Assume tenant de teste, licenças e plataformas elegíveis quando necessário. As questões Q001–Q015 são revisões didáticas das anteriores; [histórico original](sessao-001-q01-q15.md) preservado. Q016–Q120 são novas.

**Instruções:** responda sem consultar o [gabarito comentado](gabarito-120.md). Escolha uma opção salvo indicação de múltipla seleção (número exato indicado), associação ou ordenação. Estudos de caso têm contexto compartilhado. Pontue 1 por item integralmente correto; não equivale à pontuação Microsoft.

## Domínio 1 — Preparar infraestrutura para dispositivos (27 questões)

### Q002 — Resposta única

Empresa usa Microsoft Intune e Microsoft Entra ID. Apenas dispositivos criptografados com BitLocker podem acessar o Exchange Online. O que configurar?

- **A)** Configuration Profile apenas
- **B)** Compliance Policy + Conditional Access
- **C)** Update Ring
- **D)** Administrative Templates

### Q006 — Resposta única

Permitir acesso ao SharePoint Online apenas de dispositivos corporativos identificados por atributo confiável, bloquear os pessoais e exigir MFA para usuários fora da rede corporativa. Qual solução central permite configurar essas condições?

- **A)** Compliance Policies apenas
- **B)** Conditional Access Policies
- **C)** Security Baselines
- **D)** Administrative Templates

### Q010 — Resposta única

Empresa tem Entra ID, Intune e Defender for Endpoint. Quer exigir conformidade para o Teams, marcar dispositivos HIGH risk como não conformes e configurar uma política específica de MFA para convidados. Qual arquitetura atende melhor?

- **A)** Security Baselines + Update Rings
- **B)** Conditional Access Policies integradas ao Intune e Defender for Endpoint
- **C)** Configuration Profiles + Compliance Policies apenas
- **D)** Windows Autopilot + Administrative Templates

### Q014 — Múltipla seleção

Windows 11 gerenciados pelo Intune. Exigir conformidade para Microsoft 365 e restringir acesso a dispositivos corporativos usando filtro de dispositivo com atributo de propriedade confiável. Quais duas soluções centrais devem ser configuradas? Escolha DUAS.

- **A)** Conditional Access
- **B)** Compliance Policies
- **C)** Security Baselines
- **D)** App Protection Policies
- **E)** Windows Autopilot

### Q016 — Associação

Associe cada cenário de identidade: 1) notebook corporativo cloud-only cujo usuário entra com conta empresarial; 2) notebook pessoal com login local e conta de trabalho adicionada; 3) computador ingressado em AD local que também deve possuir identidade Entra. Cada alternativa é usada uma vez.

- **A)** Microsoft Entra hybrid joined
- **B)** Microsoft Entra joined
- **C)** Microsoft Entra registered

### Q017 — Resposta única

Um funcionário usa laptop pessoal e pretende manter seu login local, mas adicionar conta de trabalho para acessar recursos. Qual identidade de dispositivo é adequada?

- **A)** Microsoft Entra hybrid joined
- **B)** Windows Autopilot self-deploying
- **C)** Microsoft Entra joined
- **D)** Microsoft Entra registered

### Q018 — Resposta única

Equipe precisa remover grupos excessivos do grupo Administrators local de computadores gerenciados, mantendo apenas os grupos autorizados. Qual política?

- **A)** Endpoint security Account protection / Local user group membership
- **B)** Conditional Access
- **C)** App protection policy
- **D)** Windows LAPS sozinho

### Q019 — Resposta única

O grupo de implantação deve incluir automaticamente novos dispositivos Windows com atributo de sistema operacional compatível. Qual tipo de grupo?

- **A)** Grupo Microsoft 365 de usuários atribuídos
- **B)** Grupo de distribuição de correio
- **C)** Grupo de segurança com associação dinâmica de dispositivos
- **D)** Grupo de segurança estático

### Q020 — Múltipla seleção

Novos usuários licenciados devem inscrever automaticamente computadores Windows ao ingressar no Entra. Quais duas condições configurar?

Selecione 2 alternativas.

- **A)** Configurar apenas uma regra de firewall
- **B)** Escopo MDM de usuários incluindo os usuários-alvo
- **C)** Licenciamento Intune e Entra adequado
- **D)** Atribuir política de MAM exclusivamente
- **E)** Desativar inscrição MDM

### Q021 — Resposta única

Funcionários não conseguem inscrever Android pessoal, mas corporativos funcionam. Qual configuração examinar primeiro?

- **A)** Política de senha do Windows LAPS
- **B)** Configuração de ESP
- **C)** Política de atualização de recurso Windows
- **D)** Restrições de inscrição de plataforma e propriedade

### Q022 — Resposta única

Uma frota Android de coletores de estoque sem usuário fixo executará apenas aplicações autorizadas. Qual modo de inscrição?

- **A)** Apple User Enrollment
- **B)** Windows Autopilot pre-provisioning
- **C)** Android Enterprise dedicated devices
- **D)** Android Enterprise personally owned work profile

### Q023 — Resposta única

Smartphones Android corporativos terão aplicativos de trabalho e espaço pessoal separado. Qual modo?

- **A)** Android Enterprise dedicated
- **B)** Corporate-owned devices with a work profile
- **C)** Apple Automated Device Enrollment
- **D)** Personally owned work profile

### Q024 — Resposta única

Uma empresa distribui Android corporativo de uso exclusivamente profissional. O usuário será associado ao aparelho. Qual inscrição?

- **A)** Android Enterprise fully managed
- **B)** Personally owned work profile
- **C)** Dedicated sem afinidade de usuário
- **D)** MAM sem inscrição

### Q025 — Resposta única

Para BYOD Android, a equipe deseja gerenciar um perfil corporativo sem acessar dados pessoais. Qual modo?

- **A)** Dedicated
- **B)** Corporate-owned work profile
- **C)** Fully managed
- **D)** Personally owned work profile

### Q026 — Resposta única

iPhones adquiridos via Apple Business Manager devem se inscrever no Intune durante Setup Assistant. Qual tecnologia?

- **A)** Android zero-touch
- **B)** Windows Autopilot
- **C)** Automated Device Enrollment (ADE)
- **D)** Apple User Enrollment

### Q027 — Resposta única

A organização quer inscrição BYOD de iOS com separação de dados e privacidade ampliada. Qual método avaliar?

- **A)** Automated Device Enrollment para aparelhos corporativos
- **B)** Apple User Enrollment
- **C)** Windows hybrid join
- **D)** Android fully managed

### Q028 — Múltipla seleção

Para inscrever Macs corporativos via ADE, quais dois elementos são necessários?

Selecione 2 alternativas.

- **A)** Atribuir dispositivos ao servidor MDM e perfil ADE
- **B)** Habilitar Samsung Knox
- **C)** Vincular token de inscrição do Apple Business Manager ao Intune
- **D)** Criar um pacote intunewin
- **E)** Criar política de update ring

### Q029 — Resposta única

Samsung adquirido por revendedor participante deve receber configuração inicial de inscrição sem preparação manual. Qual integração?

- **A)** Apple School Manager
- **B)** Windows Autopilot
- **C)** Endpoint Analytics
- **D)** Samsung Knox Mobile Enrollment

### Q030 — Resposta única

Para Android de múltiplos fabricantes elegíveis adquiridos de revendedores participantes, qual serviço automatiza enrollment inicial?

- **A)** Google zero-touch enrollment
- **B)** Windows LAPS
- **C)** Entra Connect Sync
- **D)** Apple ADE

### Q031 — Múltipla seleção

Dois técnicos regionais devem gerenciar apenas os dispositivos de sua filial. Quais dois controles são necessários?

Selecione 2 alternativas.

- **A)** Conceder Global Administrator aos dois
- **B)** Criar um update ring por filial apenas
- **C)** Usar um único grupo All devices sem escopo
- **D)** Scope tags nos objetos gerenciados
- **E)** RBAC com grupos de escopo apropriados

### Q032 — Resposta única

Um técnico precisa ler inventário e executar sincronização, mas não apagar dispositivos. Qual abordagem de menor privilégio?

- **A)** Intune Administrator sem restrições
- **B)** Global Administrator
- **C)** Função Intune personalizada com permissões específicas
- **D)** Owner de todos os grupos

### Q033 — Resposta única

Uma alteração em aplicativo protegido deve depender de aprovação de outro administrador. Qual recurso?

- **A)** Conditional Access report-only
- **B)** Device Clean-up Rules
- **C)** Windows Hello for Business
- **D)** Multi Admin Approval

### Q034 — Resposta única

A administração de Cloud PCs exige conceder direitos específicos, evitando acesso total ao tenant. Qual abordagem?

- **A)** Função Windows 365 apropriada e escopo de administração
- **B)** Grupo dinâmico sem função
- **C)** Conta local padrão do Cloud PC
- **D)** Global Administrator para todos os técnicos

### Q035 — Ordenação

A TI quer aplicar Conditional Access para exigir conformidade em produção, sem bloqueio inesperado. Os grupos, licenças e políticas de compliance já existem. Ordene as ações do primeiro passo ao último.

- **A)** Habilitar política para o grupo piloto e validar acesso real
- **B)** Criar política em report-only, com escopo e exclusões de emergência apropriados
- **C)** Expandir aos demais grupos após aceite
- **D)** Examinar sign-in logs e impacto previsto

### Q036 — Resposta única

Uma política de conformidade marca imediatamente como não conforme um dispositivo após falha em requisito de senha. A TI quer oferecer 24 horas para correção antes de declarar não conformidade, mantendo o restante da política. Qual ajuste?

- **A)** Alterar a configuração de frequência do Windows Update
- **B)** Definir o agendamento da ação Mark device noncompliant em Actions for noncompliance
- **C)** Excluir todos os usuários de Conditional Access
- **D)** Alterar o tipo de ingresso do dispositivo


### Q037 — Resposta única

A empresa deseja autenticação Windows resistente a phishing com chave vinculada ao dispositivo e PIN ou biometria. Qual solução?

- **A)** Senha local compartilhada
- **B)** Security Baseline sem configuração de identidade
- **C)** BitLocker recovery password
- **D)** Windows Hello for Business

### Q038 — Resposta única

A organização deseja senhas distintas e rotacionadas para o administrador local e controlar quem acessa a recuperação. Qual recurso?

- **A)** Windows LAPS com backup no Entra ID e permissões de leitura limitadas
- **B)** App Protection Policies
- **C)** Senha local única via script
- **D)** Windows Hello for Business

## Domínio 2 — Gerenciar e manter dispositivos (33 questões)

### Q001 — Resposta única

Uma empresa possui computadores Windows 11 recém-adquiridos para funcionários remotos. O usuário recebe o notebook em casa, a TI não deve configurar o equipamento manualmente, o computador ingressa no Microsoft Entra ID e aplicativos e políticas são aplicados após login. Qual solução atende melhor?

- **A)** Windows Deployment Services (WDS)
- **B)** Windows Autopilot
- **C)** Group Policy
- **D)** Microsoft Configuration Manager (SCCM)

### Q011 — Múltipla seleção

Empresa usa Intune para dispositivos Windows 11 corporativos. Precisa distribuir certificados digitais, configurar Wi-Fi corporativo automaticamente e evitar intervenção manual. Escolha DUAS.

- **A)** Criar um Configuration Profile de Wi-Fi
- **B)** Configurar App Protection Policies
- **C)** Implantar certificados usando PKCS ou SCEP
- **D)** Criar Compliance Policies apenas
- **E)** Configurar Windows Autopilot

### Q015 — Múltipla seleção

Novos dispositivos registrados no Autopilot clássico devem ingressar no Entra ID em modo user-driven com usuário padrão. Apps corporativos já estão atribuídos como Required; a TI quer bloquear acesso ao desktop até que apps selecionados terminem de instalar. Quais dois recursos configurar? Escolha DUAS.

- **A)** Windows Autopilot Deployment Profile
- **B)** Device Compliance Policies
- **C)** Enrollment Status Page (ESP)
- **D)** Security Baselines
- **E)** App Protection Policies

### Q039 — Resposta única

Para implantação clássica de laptops Autopilot previamente registrados, qual perfil define o modo de ingresso e escolhas OOBE?

- **A)** Enrollment Status Page isolada
- **B)** Feature Update Policy
- **C)** Windows Autopilot deployment profile
- **D)** Compliance Policy

### Q040 — Resposta única

Uma empresa quer Windows Autopilot device preparation para implantação cloud-native user-driven em Windows 11 elegível, sem pré-registro de hash. Qual método?

- **A)** Device preparation policy com grupos e pré-requisitos apropriados
- **B)** Autopilot self-deploying clássico
- **C)** WDS PXE
- **D)** Hybrid join por GPO

### Q041 — Resposta única

Um revendedor prepara aplicativos e políticas no notebook antes de entregá-lo ao funcionário, que conclui sua parte depois. Qual modo clássico?

- **A)** Entra registered
- **B)** Windows Update ring
- **C)** Autopilot self-deploying
- **D)** Autopilot pre-provisioning

### Q042 — Resposta única

Um quiosque Windows corporativo sem usuário associado precisa ingressar no Entra via Autopilot clássico. Qual modo?

- **A)** Pre-provisioning user-driven
- **B)** Microsoft Entra registration
- **C)** Self-deploying mode com TPM compatível
- **D)** User-driven hybrid join

### Q043 — Resposta única

Em deployment profile cloud-native, nomes devem iniciar com BV- e conter caracteres aleatórios. Qual recurso?

- **A)** Scope tag BV
- **B)** Device name template com macro suportada
- **C)** Compliance custom JSON
- **D)** Enrollment restriction

### Q044 — Múltipla seleção

Durante OOBE, a TI exige bloquear o uso até que um conjunto de apps obrigatórios esteja instalado. Quais ações escolher?

Selecione 2 alternativas.

- **A)** Atribuir os aplicativos como Required aos alvos apropriados
- **B)** Desativar ESP
- **C)** Configurar somente uma compliance policy
- **D)** Definir apps apenas Available
- **E)** Configurar Enrollment Status Page para bloquear até apps selecionados

### Q045 — Ordenação

Ordene o plano gradual de upgrade para Windows 11. O objetivo é evitar interrupções generalizadas.

- **A)** Implantar em ondas amplas após piloto aceito
- **B)** Inventariar hardware, aplicações e prontidão
- **C)** Executar piloto em grupo representativo
- **D)** Corrigir bloqueios de compatibilidade identificados na avaliação inicial

### Q046 — Resposta única

Caso Aurora (Q46–Q48): uma empresa com licenças Windows 365 Enterprise quer fornecer Cloud PCs a 45 analistas. A rede privada Azure será administrada pela empresa e haverá uma imagem padrão da Microsoft. Qual objeto configura imagem, rede e atribuição?

- **A)** Update ring
- **B)** App protection policy
- **C)** Provisioning policy
- **D)** Windows Autopilot deployment profile

### Q047 — Resposta única

No caso Aurora, Cloud PCs precisam alcançar recursos privados em uma rede virtual Azure administrada pela empresa. Qual opção de rede avaliar?

- **A)** Microsoft Entra registered apenas
- **B)** Azure Network Connection com conectividade e DNS adequados
- **C)** Apple APNs
- **D)** Windows Autopilot hash

### Q048 — Resposta única

No caso Aurora, qual tipo de imagem Windows 365 deve ser escolhido para iniciar com imagem padrão mantida pela Microsoft sem personalização própria?

- **A)** Gallery image
- **B)** Imagem WDS via PXE
- **C)** Arquivo intunewin
- **D)** Perfil ADMX

### Q049 — Resposta única

Para facilitar migração ou troca de computador corporativo, quer preservar configurações e preferências Windows suportadas. Qual recurso avaliar?

- **A)** BitLocker key rotation
- **B)** Windows Autopatch
- **C)** Remote lock
- **D)** Windows Backup for Organizations

### Q050 — Resposta única

Empresa tem várias GPOs de domínio e quer identificar quais configurações podem ser migradas ao Intune. Qual ferramenta?

- **A)** Group Policy analytics
- **B)** App supersedence
- **C)** Device query
- **D)** Endpoint Privilege Management

### Q051 — Resposta única

Configuração de terceiro só está disponível como definição ADMX/ADML importável. Qual mecanismo usar?

- **A)** Device wipe
- **B)** Imported Administrative templates no Intune
- **C)** Compliance Policy JSON
- **D)** Apple ADE token

### Q052 — Resposta única

Um perfil Windows deve atingir somente notebooks de um modelo específico dentro de um grupo existente. Qual mecanismo adicional?

- **A)** Multi Admin Approval
- **B)** Scope tag como filtro de aplicação
- **C)** Assignment filter compatível com propriedade do modelo
- **D)** Retire

### Q053 — Resposta única

Durante inscrição, um grupo precisa receber dispositivos rapidamente com base no perfil de enrollment compatível, sem esperar regra dinâmica convencional. Qual mecanismo avaliar?

- **A)** Grupo de distribuição de e-mail
- **B)** Security baseline
- **C)** Conditional Access named location
- **D)** Enrollment time grouping

### Q054 — Resposta única

A TI deseja aplicar lista de redes Wi-Fi e restrições em Android Enterprise corporativo. Qual recurso?

- **A)** Device configuration profile para Android Enterprise
- **B)** App Protection sem MDM
- **C)** Apple Business Manager
- **D)** Windows Settings Catalog para Windows

### Q055 — Resposta única

iPads supervisionados precisam impedir modificações de determinadas configurações do sistema. Qual recurso?

- **A)** Windows LAPS
- **B)** Cloud PC provisioning policy
- **C)** Perfil de restrições ou Settings Catalog iOS/iPadOS
- **D)** Android dedicated enrollment

### Q056 — Resposta única

Macs gerenciados precisam receber configurações suportadas do macOS. Qual recurso?

- **A)** Settings Catalog para macOS
- **B)** Windows update ring
- **C)** Android zero-touch
- **D)** Device compliance apenas

### Q057 — Resposta única

Uma frota Zebra Android Enterprise de inventário precisa controlar opções específicas do fabricante. Qual mecanismo avaliar?

- **A)** Apple ADE
- **B)** Entra named locations
- **C)** Windows Autopilot profile
- **D)** OEMConfig com aplicativo compatível do fabricante

### Q058 — Resposta única

Usuários padrão precisam elevar somente um instalador aprovado sem ingressar no grupo Administrators. Qual solução?

- **A)** Endpoint Privilege Management com regra de elevação específica
- **B)** Adicionar todos como administradores locais
- **C)** Alterar nível de compliance
- **D)** Windows LAPS entregando senha a todos

### Q059 — Resposta única

A equipe precisa distribuir software Win32 pré-empacotado e gerenciado em catálogo de terceiros suportados. Qual add-on?

- **A)** Cloud PKI
- **B)** Advanced Analytics
- **C)** Enterprise App Management / Enterprise App Catalog
- **D)** Remote Help

### Q060 — Resposta única

Técnico deve assistir remotamente usuário com identidade corporativa, usando papéis e auditoria Intune. Qual recurso?

- **A)** Intune Remote Help
- **B)** Windows Autopatch
- **C)** Device query KQL
- **D)** Cloud PKI

### Q061 — Resposta única

A equipe precisa emitir certificados para autenticação Wi-Fi sem manter uma CA local. Qual recurso Intune Suite avaliar?

- **A)** Endpoint Analytics
- **B)** App supersedence
- **C)** Windows LAPS
- **D)** Microsoft Cloud PKI

### Q062 — Resposta única

Aplicativos BYOD iOS/Android precisam acessar recursos internos por túnel sem gerenciar o dispositivo inteiro. Qual opção?

- **A)** Intune update rings
- **B)** Rede virtual Cloud PC como única solução
- **C)** Microsoft Tunnel for MAM com gateway e apps suportados
- **D)** Windows Autopilot self-deploying

### Q063 — Resposta única

A equipe quer identificar anomalias de desempenho em um conjunto de dispositivos e receber insights proativos. Qual add-on?

- **A)** Cloud PKI
- **B)** Intune Advanced Analytics
- **C)** Enrollment Status Page
- **D)** Windows LAPS

### Q064 — Resposta única

Um usuário saiu e devolveu notebook; a TI precisa apagar dados e restaurar dispositivo para novo provisionamento. Qual ação planejada?

- **A)** Wipe conforme política de retenção e autorização
- **B)** Restart
- **C)** Sync
- **D)** Rotate BitLocker keys

### Q065 — Resposta única

Um usuário BYOD inscrito deixa a empresa. A TI pretende remover dados e configurações gerenciados sem resetar o aparelho inteiro. Qual ação?

- **A)** Wipe de fábrica
- **B)** Restart
- **C)** Remote Help
- **D)** Retire para plataforma e cenário suportados

### Q066 — Resposta única

A TI acabou de atribuir um perfil para 30 notebooks Windows compatíveis e online. Precisa solicitar check-in sem apagar ou reiniciar os dispositivos, com menor esforço administrativo. Qual ação?

- **A)** Executar Sync como ação remota em massa nos dispositivos selecionados
- **B)** Wipe em massa
- **C)** Restart de cada dispositivo
- **D)** Excluir os dispositivos do Intune


### Q067 — Múltipla seleção

Quais duas ações são apropriadas após suspeita de exposição de credenciais de recuperação de um notebook, sem apagar seus dados?

Selecione 2 alternativas.

- **A)** Rotate BitLocker recovery key
- **B)** Desabilitar criptografia
- **C)** Wipe irrestrito do computador
- **D)** Excluir dispositivo do Entra
- **E)** Rotate Windows LAPS local admin password

### Q068 — Múltipla seleção

Suporte precisa investigar falha de inscrição de um usuário e coletar evidências do Windows gerenciado. Quais dois recursos usar?

Selecione 2 alternativas.

- **A)** Collect diagnostics no dispositivo suportado
- **B)** Apple ADE token renewal
- **C)** Troubleshooting + support por usuário
- **D)** Feature update policy
- **E)** App Protection selective wipe

## Domínio 3 — Proteger dispositivos (21 questões)

### Q003 — Resposta única

Empresa usa Intune para Windows 11. Administrador precisa aplicar configurações de segurança recomendadas pela Microsoft rapidamente, minimizando esforço administrativo. Qual recurso?

- **A)** Compliance Policies
- **B)** Security Baselines
- **C)** Windows Autopilot
- **D)** Update Rings

### Q005 — Resposta única

Computadores Windows 11 gerenciados pelo Intune devem receber atualizações de qualidade automaticamente, adiar atualizações de recurso por 30 dias e respeitar horários ativos. Qual recurso?

- **A)** Feature Update Policy
- **B)** Update Rings for Windows 10 and later
- **C)** Compliance Policy
- **D)** Windows Autopilot

### Q007 — Resposta única

Empresa usa Intune e Defender for Endpoint; deseja identificar dispositivos comprometidos, atribuir risco e usar esse risco nas políticas de acesso. O que configurar?

- **A)** Device Compliance Policies com integração do Defender for Endpoint
- **B)** Security Baselines
- **C)** Windows Autopilot
- **D)** App Protection Policies

### Q008 — Resposta única

Computadores Windows 11 gerenciados pelo Intune devem permanecer na versão uma versão-alvo do Windows 11 ainda em suporte, sem passar automaticamente para versões posteriores enquanto a política estiver em vigor, mas devem continuar recebendo atualizações de segurança. Qual solução?

- **A)** Update Rings
- **B)** Feature Update Policy
- **C)** Quality Update Policy
- **D)** Security Baseline

### Q012 — Múltipla seleção

Windows 11 gerenciados. O Defender for Endpoint deve fornecer risco de dispositivo ao Intune, e dispositivos com risco HIGH devem ficar não conformes e perder acesso ao Microsoft 365. Já existe política de conformidade adequada com limite de risco Medium. Quais dois componentes adicionais configurar? Escolha DUAS.

- **A)** Conditional Access
- **B)** Security Baselines
- **C)** Defender for Endpoint integration
- **D)** Windows Update Rings
- **E)** Administrative Templates

### Q069 — Resposta única

Uma empresa deseja configurar proteção em tempo real e verificação agendada do Microsoft Defender Antivirus em computadores gerenciados. Qual política?

- **A)** Device compliance apenas
- **B)** Windows Autopilot profile
- **C)** App configuration policy
- **D)** Endpoint security Antivirus

### Q070 — Resposta única

A TI quer criptografar unidades do sistema e depositar chaves de recuperação no Entra para equipamentos Windows elegíveis. Qual recurso?

- **A)** Endpoint security Disk encryption (BitLocker)
- **B)** App Protection
- **C)** Windows LAPS
- **D)** Conditional Access sozinho

### Q071 — Resposta única

Um funcionário precisa recuperar a chave BitLocker do próprio dispositivo sem chamar suporte. Qual condição verificar?

- **A)** Ativar Windows Autopatch
- **B)** Permissão e configuração de recuperação de chave pelo próprio usuário no Entra
- **C)** Atribuir Global Administrator ao funcionário
- **D)** Desabilitar BitLocker

### Q072 — Resposta única

A TI precisa permitir entrada TCP 443 em um serviço interno somente no perfil de rede corporativo apropriado. Qual política?

- **A)** Feature update policy
- **B)** Compliance Policy
- **C)** Endpoint security Firewall rules com escopo e perfil restritos
- **D)** Windows Hello for Business

### Q073 — Resposta única

Quer testar se uma regra que impede aplicativos Office de criarem processos filhos causará impacto antes de bloquear. Qual modo inicial?

- **A)** App protection wipe
- **B)** Conditional Access grant block
- **C)** BitLocker silent encryption
- **D)** Attack surface reduction em Audit

### Q074 — Resposta única

Uma organização quer impedir execução de binários não autorizados por políticas de confiança de código. Qual recurso?

- **A)** App Control for Business
- **B)** Update Rings
- **C)** Quiet Time
- **D)** Defender Antivirus scan schedule

### Q075 — Múltipla seleção

Notebooks já inscritos estão sem telemetria EDR. Quais duas ações integrar?

Selecione 2 alternativas.

- **A)** Conectar Intune ao Defender for Endpoint conforme pré-requisitos
- **B)** Configurar perfil Wi-Fi
- **C)** Habilitar BitLocker isoladamente
- **D)** Implantar política EDR de onboarding para dispositivos-alvo
- **E)** Criar apenas anel de atualização

### Q076 — Resposta única

Analista vê alerta de malware em equipamento. Precisa interromper comunicação de rede do dispositivo sem apagar dados, preservando canal de investigação quando suportado. Qual ação?

- **A)** Isolate device no Microsoft Defender for Endpoint
- **B)** Intune Wipe
- **C)** Remove app assignment
- **D)** Restart do Intune

### Q077 — Resposta única

Um KB de segurança urgente e suportado precisa ser entregue antes do prazo normal dos anéis de atualização. Qual política usar?

- **A)** Autopilot deployment profile
- **B)** Security baseline
- **C)** Feature update policy
- **D)** Expedited quality update policy

### Q078 — Resposta única

Administradores desejam distribuir atualizações em ondas gerenciadas, reduzir manutenção de grupos e acompanhar implantação em dispositivos elegíveis. Qual serviço?

- **A)** Windows Autopatch com grupos e políticas
- **B)** App control
- **C)** Microsoft Tunnel
- **D)** Windows Autopilot

### Q079 — Resposta única

É necessário reduzir reinicializações de patches de segurança de Windows elegível. Qual opção de atualização avaliar?

- **A)** Feature update deferral de 365 dias
- **B)** Windows Autopilot Reset
- **C)** Hotpatch policy
- **D)** Desativar reinicializações indefinidamente

### Q080 — Resposta única

Para iPads e Macs gerenciados elegíveis, deseja definir políticas modernas de atualização por declaração. Qual recurso?

- **A)** Settings Catalog com configurações de atualização Apple compatíveis
- **B)** Windows update ring
- **C)** Android FOTA
- **D)** Security baseline Windows

### Q081 — Resposta única

Terminais Android corporativos precisam de política de atualização de firmware via fabricante compatível. Qual abordagem?

- **A)** Apple ADE
- **B)** Microsoft 365 Apps admin center
- **C)** Windows Feature Updates
- **D)** FOTA suportado pelo OEM e perfis Intune aplicáveis

### Q082 — Resposta única

Uma filial possui 80 notebooks baixando os mesmos conteúdos e precisa reduzir tráfego WAN. Qual configurar?

- **A)** Autopilot self-deploying
- **B)** Conditional Access
- **C)** Delivery Optimization com modo de download e agrupamento adequados
- **D)** Desabilitar Windows Update

### Q083 — Resposta única

Um grupo piloto não recebeu feature update aprovada. Qual primeira verificação?

- **A)** Wipe imediato de todos os PCs
- **B)** Relatórios de atualização no Intune, prontidão, erros e safeguard holds
- **C)** Excluir todos os grupos
- **D)** Reexecutar Autopilot em massa

### Q084 — Resposta única

Um administrador precisa atualizar imediatamente as assinaturas antimalware de máquinas Windows gerenciadas compatíveis. Qual ação remota?

- **A)** Update Microsoft Defender Antivirus security intelligence
- **B)** Retire
- **C)** Rotate BitLocker recovery keys
- **D)** Windows Autopilot Reset

## Domínio 4 — Gerenciar e proteger aplicativos (21 questões)

### Q004 — Resposta única

Funcionários acessam Microsoft 365 em dispositivos Android/iOS pessoais com aplicativos compatíveis que NÃO devem ser registrados no Intune; proteger dados corporativos e impedir copiar/colar para apps pessoais. Melhor solução?

- **A)** Device Compliance Policies
- **B)** Windows Autopilot
- **C)** App Protection Policies (MAM)
- **D)** Group Policy

### Q009 — Resposta única

Proteger dados corporativos em Android/iOS pessoais, impedir que arquivos corporativos sejam salvos em armazenamento pessoal, sem exigir registro MDM completo. Melhor solução?

- **A)** Device Configuration Profiles
- **B)** Device Compliance Policies
- **C)** App Protection Policies
- **D)** Windows Autopilot

### Q013 — Associação

Associe: 1. Impedir copiar/colar dados corporativos para apps pessoais; 2. Verificar BitLocker; 3. Aplicar configurações padrão de segurança recomendadas pela Microsoft. Opções: A) Security Baselines; B) Compliance Policies; C) App Protection Policies.

- A) Security Baselines
- B) Compliance Policies
- C) App Protection Policies

### Q085 — Ordenação

Um instalador EXE foi validado em laboratório, aceita instalação silenciosa e possui arquivos auxiliares. Ordene o fluxo para implantação Win32 no Intune.

- **A)** Atribuir o aplicativo a um grupo piloto
- **B)** Empacotar o conteúdo em .intunewin
- **C)** Monitorar o status de implantação do piloto
- **D)** Criar app Win32 e definir comandos, requisitos e detecção

### Q086 — Resposta única

O instalador Win32 retorna sucesso, mas o console informa que o app não foi detectado. O que verificar primeiro?

- **A)** Detection rules e artefatos efetivamente instalados
- **B)** Conditional Access policy
- **C)** BitLocker encryption status
- **D)** Scope tags apenas

### Q087 — Associação

Associe cada configuração Win32: 1) limitar instalação a Windows x64 e disco suficiente; 2) confirmar presença de um arquivo de versão específica após instalar; 3) instalar runtime antes do app principal; 4) substituir a versão anterior. Use cada opção uma vez.

- **A)** Supersedence
- **B)** Detection rules
- **C)** Dependencies
- **D)** Requirement rules

### Q088 — Resposta única

App A depende de runtime B empacotado como Win32 e deve instalá-lo antes. Qual relação?

- **A)** Available assignment de B isoladamente
- **B)** Supersedence com desinstalação de A
- **C)** Dependencies com instalação automática habilitada
- **D)** Policy set de compliance

### Q089 — Resposta única

Versão nova de software substitui uma versão anterior que precisa ser removida. Qual recurso?

- **A)** App dependency
- **B)** Device enrollment restriction
- **C)** Windows Feature Update
- **D)** Win32 app supersedence com opção Uninstall previous version se necessária

### Q090 — Resposta única

Usuários podem solicitar instalação voluntária de um app no Company Portal. Qual intenção de atribuição?

- **A)** Available for enrolled devices
- **B)** Retire
- **C)** Uninstall
- **D)** Required

### Q091 — Resposta única

Um app corporativo obrigatório deve ser instalado mesmo sem acesso de administrador local, executando no contexto da máquina. Qual combinação?

- **A)** Windows LAPS para todos
- **B)** Required assignment e install behavior System
- **C)** Available e contexto User obrigatoriamente
- **D)** App Protection e MFA

### Q092 — Resposta única

A TI deseja distribuir aplicativo disponível no novo Microsoft Store para Windows através do Intune. Qual tipo?

- **A)** Apple volume app
- **B)** Android Managed Google Play
- **C)** Microsoft Store app (new)
- **D)** Windows Autopilot profile

### Q093 — Resposta única

Equipe deseja limitar notificações de apps Microsoft compatíveis em Android/iOS fora do expediente. Qual política?

- **A)** Windows active hours
- **B)** Enrollment restrictions
- **C)** App supersedence
- **D)** Quiet Time policy

### Q094 — Resposta única

Microsoft 365 Apps deve ser instalado com conjunto selecionado de aplicativos e canal de atualização previsto. Qual opção?

- **A)** Microsoft 365 Apps deployment em Intune ou ODT com configuração XML
- **B)** Apple ADE
- **C)** Feature Update Policy
- **D)** Compliance Policy

### Q095 — Resposta única

A TI quer acompanhar versões e integridade de Microsoft 365 Apps da organização, além de configurações de atualização do Office. Qual portal específico?

- **A)** Windows Autopilot portal
- **B)** Defender XDR incidents
- **C)** Microsoft 365 Apps admin center
- **D)** Apple Business Manager

### Q096 — Resposta única

Empresa possui licenças de app iOS adquiridas por Apps and Books e pretende distribuí-las no Intune. Qual integração?

- **A)** Apple Business Manager Apps and Books location token
- **B)** Android zero-touch
- **C)** Microsoft Store app (new)
- **D)** Windows LAPS

### Q097 — Resposta única

Android Enterprise precisa receber aplicativo aprovado da loja corporativa. Qual fonte?

- **A)** Windows Store new
- **B)** Windows Backup
- **C)** Apple Apps and Books
- **D)** Managed Google Play

### Q098 — Resposta única

Um aplicativo está atribuído como Required, mas apenas 30% instalaram. Qual investigação é mais útil?

- **A)** Desativar compliance de todos
- **B)** Alterar CA sem consultar relatórios
- **C)** Status de instalação por dispositivo e usuário, códigos de erro e logs IME se Win32
- **D)** Apagar tenant

### Q099 — Múltipla seleção

Caso Horizonte (Q099–Q102): a empresa permite celulares Android pessoais sem inscrição MDM, com licenças e apps compatíveis. Outlook deve aceitar somente transferência de dados para outros apps gerenciados e exigir PIN do app. Quais dois controles?

Selecione 2 alternativas.

- **A)** Windows compliance BitLocker
- **B)** Windows Hello for Business
- **C)** App protection data transfer restrictions
- **D)** App protection access requirements (PIN)
- **E)** Update Ring

### Q100 — Múltipla seleção

No caso Horizonte, usuários móveis precisam acessar Exchange Online apenas por aplicativos compatíveis com política de proteção efetivamente aplicada. Selecione duas configurações complementares.

- **A)** Política de conformidade Windows com BitLocker
- **B)** Conditional Access com Require app protection policy para plataformas e recursos-alvo
- **C)** App configuration para endereço de e-mail, isoladamente
- **D)** App protection policy atribuída aos usuários e apps compatíveis
- **E)** Feature Update policy


### Q101 — Resposta única

No caso Horizonte, Outlook móvel gerenciado deve iniciar com configurações corporativas predefinidas, sem necessariamente impedir cópia de dados. Qual política?

- **A)** Security baseline
- **B)** Windows Autopilot
- **C)** App protection policy exclusivamente
- **D)** App configuration policy

### Q102 — Resposta única

No caso Horizonte, um empregado com celular pessoal não inscrito saiu da empresa e precisa ter dados corporativos de apps gerenciados removidos sem apagar fotos pessoais. Qual ação?

- **A)** Windows Autopilot Reset
- **B)** Rotate BitLocker key
- **C)** App selective wipe
- **D)** Device factory wipe

## Domínio 5 — Otimizar operações (18 questões)

### Q103 — Resposta única

Uma automação PowerShell precisa listar managedDevices do Intune sem alterar objetos. Qual abordagem de menor privilégio?

- **A)** Graph com Directory.ReadWrite.All sem necessidade
- **B)** Microsoft Graph com DeviceManagementManagedDevices.Read.All e autenticação adequada
- **C)** Chamadas sem autenticação
- **D)** Conta Global Administrator com senha em texto

### Q104 — Múltipla seleção

Script não interativo precisa acessar Graph de forma segura para relatórios autorizados. Quais duas práticas adotar?

Selecione 2 alternativas.

- **A)** Certificado, identidade gerenciada ou credencial protegida conforme ambiente
- **B)** Identidade de aplicativo ou gerenciada com permissões mínimas
- **C)** Conceder todas as permissões Graph
- **D)** Salvar senha de administrador em repositório
- **E)** Ignorar renovação de credenciais

### Q105 — Resposta única

Uma consulta Graph retorna a primeira página e @odata.nextLink. Como coletar todos os resultados?

- **A)** Aumentar tamanho de página indefinidamente
- **B)** Repetir primeira URL até obter todos
- **C)** Usar DELETE para liberar paginação
- **D)** Seguir nextLink até não existir nova página

### Q106 — Resposta única

Um inventário Graph em lote recebe HTTP 429. Qual resposta do cliente é mais adequada?

- **A)** Respeitar Retry-After e aplicar backoff
- **B)** Ignorar erro e registrar sucesso
- **C)** Elevar permissões para Global Admin
- **D)** Repetir em loop sem espera

### Q107 — Múltipla seleção

A empresa exige verificar presença de serviço interno específico como critério de conformidade Windows, não disponível nas opções padrão. Quais dois artefatos criar?

Selecione 2 alternativas.

- **A)** Security Baseline padrão
- **B)** Pacote Win32 de qualquer app
- **C)** Script que sempre retorna conforme
- **D)** Arquivo JSON de regras de custom compliance
- **E)** Script de descoberta PowerShell que retorna JSON

### Q108 — Resposta única

Uma recomendação de agente Security Copilot sugere alterar política de privilégios. Qual é a resposta administrativa mais adequada?

- **A)** Ignorar logs porque IA é infalível
- **B)** Aplicar toda recomendação automaticamente em produção
- **C)** Validar evidências, escopo e efeitos, testar e aprovar mudança conforme governança
- **D)** Desabilitar RBAC para IA

### Q109 — Resposta única

Security Copilot identifica comportamento anômalo de inscrição em notebook. Qual procedimento inicial?

- **A)** Apagar imediatamente todos os dispositivos do usuário
- **B)** Desabilitar autenticação multifator
- **C)** Classificar automaticamente como falso positivo
- **D)** Correlacionar usuário, dispositivo, horário e logs Intune/Entra/Defender antes de decidir

### Q110 — Resposta única

Uma equipe recebe sugestão de Copilot para consulta KQL de inventário. Qual passo antes de executar?

- **A)** Revisar tabelas e propriedades suportadas e escopo da consulta
- **B)** Usar consulta para alterar firmware
- **C)** Conceder acesso total permanente
- **D)** Executar qualquer KQL como comando PowerShell no cliente

### Q111 — Resposta única

Um dispositivo corporativo Windows compatível está online e precisa retornar a lista atual de processos. Qual ferramenta?

- **A)** Apple ADE
- **B)** Intune Device query usando KQL e licença Advanced Analytics apropriada
- **C)** Update Rings
- **D)** App protection policy

### Q112 — Resposta única

A direção quer comparar conformidade por plataforma e exportar resultados para reunião de auditoria. Qual abordagem?

- **A)** Novo perfil Autopilot
- **B)** Wipe dos dispositivos não conformes
- **C)** Relatório Intune de compliance com filtros e exportação
- **D)** Entra Password Reset

### Q113 — Resposta única

Após implantação de aplicativo, usuários reclamam de lentidão na inicialização do Windows. Qual recurso fornece indicador agregado de desempenho?

- **A)** Security Baselines
- **B)** Apple enrollment token
- **C)** Windows LAPS
- **D)** Endpoint Analytics Startup performance

### Q114 — Resposta única

Uma aplicação trava com frequência em vários notebooks. Qual métrica no Endpoint Analytics ajuda localizar o impacto?

- **A)** Application reliability (falhas e uso dos aplicativos)
- **B)** Quantidade de scope tags
- **C)** Autopilot serial number
- **D)** BitLocker key age

### Q115 — Ordenação

A equipe já tem licenças Remediations e quer corrigir periodicamente um serviço local desconfigurado. Ordene as ações, assumindo que os scripts serão testados antes da atribuição.

- **A)** Atribuir e agendar o pacote em piloto
- **B)** Desenvolver scripts de detecção e correção e testar em laboratório
- **C)** Validar resultados, ampliar escopo e monitorar
- **D)** Criar pacote Remediations no Intune importando os dois scripts

### Q116 — Resposta única

A equipe quer rodar correção em horários definidos, verificar mudanças e evitar ações repetidas desnecessárias. Qual princípio aplicar?

- **A)** Scripts idempotentes, detecção confiável, agenda e monitoramento de resultados
- **B)** Executar script destrutivo a cada login sem verificação
- **C)** Retornar exit 1 sempre
- **D)** Remover logs do processo

### Q117 — Resposta única

O Intune apresenta falhas de sincronização simultâneas em várias regiões. Antes de alterar centenas de dispositivos, onde verificar incidentes Microsoft?

- **A)** Windows LAPS
- **B)** Company Portal de somente um usuário
- **C)** Perfil Wi-Fi de cada usuário
- **D)** Service health no centro de administração Microsoft 365/Intune

### Q118 — Resposta única

A Microsoft anunciou mudança futura nas políticas de um serviço. Onde acompanhar e planejar antes da implantação?

- **A)** Device wipe status
- **B)** Windows Hello PIN settings
- **C)** Message center
- **D)** App detection rules

### Q119 — Resposta única

O gestor quer detectar desvios de compliance e falhas de inscrição sem consultar relatórios manualmente. Qual desenho é adequado?

- **A)** Wipe automático de qualquer desvio
- **B)** Configurar alertas/notificações suportados e monitoramento com regras e responsáveis
- **C)** Desativar políticas de compliance
- **D)** Atribuir Global Administrator a todos

### Q120 — Resposta única

A equipe precisa demonstrar melhora após Remediations em 200 equipamentos. Qual conjunto de evidências é mais útil?

- **A)** Relatório de detecções e correções antes/depois, falhas e métricas de saúde com mesma população
- **B)** Quantidade de perfis Autopilot
- **C)** Apenas total de licenças
- **D)** Uma captura de um dispositivo escolhido ao acaso


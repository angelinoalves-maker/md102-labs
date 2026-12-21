# Gabarito comentado — MD-102 (120 questões)

[Voltar ao banco sem respostas](banco-120.md) · [Guia oficial](https://learn.microsoft.com/pt-br/credentials/certifications/resources/study-guides/md-102). A divisão por domínio é didática; tópicos interdependentes podem aparecer em mais de um domínio. Não pressupõe que cada enunciado seja equiparável à dificuldade da prova real. Respostas integrais valem um ponto interno. A revisão editorial não substitui laboratório ou teste em tenant.

## Domínio 1 — Preparar infraestrutura para dispositivos

Referências Microsoft Learn para revisão:
- https://learn.microsoft.com/intune/device-enrollment/guide
- https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/scope-tags
- https://learn.microsoft.com/en-us/entra/identity/devices/overview
- https://learn.microsoft.com/en-us/intune/intune-service/
- https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview
- https://learn.microsoft.com/en-us/mem/intune/fundamentals/multi-admin-approval

### Q002 — B

Política de conformidade avalia a criptografia; acesso condicional exige dispositivo em conformidade para acessar o Exchange. Configuração de BitLocker é uma etapa distinta.

### Q006 — B

Conditional Access avalia contexto de acesso (usuário, aplicativo, local, estado/identidade do dispositivo) e aplica controles. Exigir que o dispositivo seja corporativo pode requerer filtros/atributos ou políticas adequadas de dispositivo, não apenas requisito genérico de compliant; localização confiável não equivale automaticamente a 'sem MFA'.

### Q010 — B

Defender fornece risco de dispositivo, Intune avalia conformidade e Conditional Access exige dispositivo conforme para o Teams e MFA para convidados em política própria. Não confundir risco de dispositivo e risco de login.

### Q014 — A e B

Compliance Policies avaliam conformidade; Conditional Access exige conformidade e aplica filtro/controle separado por propriedade. Um dispositivo pessoal pode estar conforme, logo compliance sozinho não basta.

### Q016 — 1-B; 2-C; 3-A

Entra join é adequado ao ingresso cloud-native, registered ao BYOD com login local e hybrid join integra identidade de domínio AD e Entra.

### Q017 — D

Registro associa o dispositivo à conta corporativa sem substituir o login local.

### Q018 — A

Local user group membership controla membros do grupo local; teste a substituição de membros para evitar bloquear suporte autorizado.

### Q019 — C

A regra dinâmica avalia atributos de dispositivo e atualiza a associação, observados licenciamento e atributos suportados.

### Q020 — B e C

Escopo MDM direciona a inscrição automática; licenças elegíveis habilitam a integração.

### Q021 — D

Restrições de enrollment podem impedir a inscrição de dispositivos pessoais por plataforma.

### Q022 — C

Dedicated mode é voltado para quiosques e equipamentos corporativos compartilhados.

### Q023 — B

COPE mantém controle corporativo com perfil de trabalho separado para uso misto.

### Q024 — A

Fully managed oferece gestão de todo o dispositivo com usuário atribuído.

### Q025 — D

O perfil pessoalmente possuído separa dados de trabalho e pessoais.

### Q026 — C

ADE integra aquisição e inscrição corporativa, mediante token e atribuição.

### Q027 — B

User Enrollment é destinado a dispositivos pessoais elegíveis, com controles limitados.

### Q028 — A e C

O vínculo ABM/MDM e a atribuição permitem a inscrição automatizada; certificado APNs também é pré-requisito do gerenciamento Apple.

### Q029 — D

KME provisiona a inscrição em aparelhos Samsung compatíveis.

### Q030 — A

Zero-touch associa dispositivos compatíveis à configuração corporativa de inscrição.

### Q031 — D e E

RBAC define permissões e grupos de escopo; tags limitam visibilidade dos objetos conforme atribuições.

### Q032 — C

Uma função personalizada permite conceder apenas ações necessárias.

### Q033 — D

MAA exige aprovação independente para recursos cobertos por políticas de acesso.

### Q034 — A

Papéis apropriados e escopo limitam administração Windows 365.

### Q035 — B → D → A → C

Report-only precede análise de impacto; piloto real valida e expansão só ocorre após aceite.

### Q036 — B

A ação de marcar dispositivo não conforme pode ser programada; o prazo de carência permite correção antes da mudança de estado. Avalie os efeitos de segurança e demais políticas aplicáveis.


### Q037 — D

WHfB usa credencial assimétrica vinculada ao dispositivo; PIN/biometria desbloqueiam a credencial.

### Q038 — A

LAPS gerencia rotação e armazenamento de senha local por dispositivo; o RBAC protege a consulta.

## Domínio 2 — Gerenciar e manter dispositivos

Referências Microsoft Learn para revisão:
- https://learn.microsoft.com/en-us/windows/deployment/windows-autopilot/
- https://learn.microsoft.com/en-us/autopilot/device-preparation/compare
- https://learn.microsoft.com/en-us/windows-365/enterprise/create-provisioning-policy
- https://learn.microsoft.com/en-us/intune/device-enrollment/windows/enable-backup-restore
- https://learn.microsoft.com/intune/intune-service/enrollment/enrollment-time-grouping
- https://learn.microsoft.com/en-us/intune/intune-service/

### Q001 — B

O Autopilot configura a experiência de provisionamento (OOBE) e, integrado ao Entra ID e Intune, permite a preparação de dispositivos remotos. Licenças, registro do dispositivo e configuração de inscrição automática devem estar corretos.

### Q011 — A e C

O perfil Wi-Fi fornece SSID/autenticação e referencia os certificados necessários; perfis PKCS/SCEP entregam certificados, dependendo da infraestrutura de PKI e dos pré-requisitos de conector/CA.

### Q015 — A e C

Deployment Profile define OOBE, ingresso e tipo de conta padrão. ESP bloqueia a experiência até a instalação dos apps obrigatórios selecionados; pressupõe atribuição Required.

### Q039 — C

O perfil define experiência OOBE e modo de implantação; ESP acompanha preparação.

### Q040 — A

Device preparation usa política própria e fluxo de usuário; verificar limitações de plataforma e ingresso.

### Q041 — D

Pre-provisioning divide o processo entre técnico e usuário.

### Q042 — C

Self-deploying provisiona sem autenticação de usuário, usando atestação TPM conforme requisitos.

### Q043 — B

O template de nome do Autopilot usa macros suportadas, dentro dos limites de nome.

### Q044 — A e E

ESP acompanha e pode bloquear progresso; a atribuição Required causa instalação.

### Q045 — B → D → C → A

Avaliar, corrigir os impedimentos conhecidos, executar piloto, medir e expandir. Novos problemas no piloto exigem correção e novo teste.

### Q046 — C

Política de provisionamento define configuração dos Cloud PCs e grupo, com licenças apropriadas.

### Q047 — B

ANC conecta o provisionamento do Cloud PC à rede Azure especificada; validar topologia e requisitos.

### Q048 — A

Imagem de galeria minimiza manutenção da imagem; apps adicionais podem ser gerenciados pelo Intune.

### Q049 — D

Windows Backup pode restaurar configurações suportadas em cenários elegíveis; não substitui backup integral de arquivos.

### Q050 — A

Group Policy analytics importa exportação XML de GPO e analisa cobertura MDM.

### Q051 — B

Importação de ADMX/ADML permite configurar políticas compatíveis, respeitando dependências e limites.

### Q052 — C

Filtros refinam atribuições por propriedades suportadas; scope tags controlam visibilidade administrativa.

### Q053 — D

Agrupamento no momento de inscrição acelera atribuição conforme suportado pelo tipo de enrollment.

### Q054 — A

Perfil de plataforma compatível distribui as configurações do dispositivo.

### Q055 — C

Perfis de configuração Apple oferecem restrições conforme supervisão e versão.

### Q056 — A

Settings Catalog configura parâmetros MDM da plataforma, ao contrário de compliance que avalia.

### Q057 — D

OEMConfig expõe configurações do fabricante via managed configurations em Android Enterprise.

### Q058 — A

EPM controla elevação por regra e mantém usuários com privilégios padrão, mediante licença.

### Q059 — C

Enterprise App Catalog facilita implantação e manutenção de aplicações catalogadas; validar licença.

### Q060 — A

Remote Help oferece sessões de assistência com autenticação, permissões e relatórios, conforme plataforma e licença.

### Q061 — D

Cloud PKI oferece infraestrutura de certificados baseada em nuvem com perfis de emissão, confiabilidade e monitoramento.

### Q062 — C

Tunnel for MAM estende acesso a apps gerenciados sem MDM completo; gateway, clientes e licença são necessários.

### Q063 — B

Advanced Analytics amplia telemetria e investigação com detecção de anomalias, conforme licença.

### Q064 — A

Wipe reinicializa e remove dados conforme opções; é destrutivo e requer consentimento/validação.

### Q065 — D

Retire remove gestão e dados corporativos suportados; wipe pode remover dados pessoais.

### Q066 — A

Sync solicita atualização de políticas; as ações remotas em massa reduzem trabalho repetitivo quando a plataforma e a ação são suportadas. A execução depende de conectividade e processamento pelo cliente.


### Q067 — A e E

Rotação substitui segredos, conforme suporte e políticas; não equivale a reprovisionar.

### Q068 — A e C

Troubleshooting correlaciona usuário, atribuições e status; coleta diagnósticos obtém logs do endpoint.

## Domínio 3 — Proteger dispositivos

Referências Microsoft Learn para revisão:
- https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-update-for-business-configure
- https://learn.microsoft.com/en-us/intune/intune-service/
- https://learn.microsoft.com/en-us/defender-endpoint/

### Q003 — B

Security Baselines fornecem conjuntos de configurações recomendadas, que devem ser revisadas e testadas antes da implantação.

### Q005 — B

Update Rings gerenciam adiamentos, instalação, reinícios e experiência de atualização. Políticas específicas de Feature Updates servem para fixar/selecionar uma versão-alvo.

### Q007 — A

Defender for Endpoint fornece avaliação de risco do dispositivo; a integração com o Intune e as políticas de conformidade consomem esse sinal. Conditional Access pode exigir conformidade para proteger aplicativos.

### Q008 — B

Feature Update Policy define a versão-alvo suportada. Atualizações de qualidade continuam conforme políticas e suporte da versão; não permaneça em versão fora de suporte.

### Q012 — A e C

Integração do Defender fornece sinal de risco e Conditional Access exige conformidade. Limite Medium marca risco High como fora da conformidade. Não há condição direta de MFA por nível de risco do dispositivo em Conditional Access.

### Q069 — D

Políticas Antivirus aplicam parâmetros do Defender; compliance verifica condições.

### Q070 — A

Política de criptografia configura BitLocker e backup de chaves; conformidade é verificação separada.

### Q071 — B

Recuperação self-service depende da chave armazenada no Entra, propriedade e configurações de autorização.

### Q072 — C

Firewall rules controlam tráfego por porta, programa, direção e perfil conforme necessário.

### Q073 — D

Audit registra violações potenciais sem bloquear; avaliar eventos antes de mudar para Block.

### Q074 — A

App Control governa confiança de execução de código; regras devem ser testadas em audit e piloto.

### Q075 — A e D

Conector e onboarding possibilitam integração e envio de telemetria; verificar status no Defender.

### Q076 — A

Isolamento limita conectividade e preserva canal Defender nos cenários suportados; exige autorização.

### Q077 — D

Expedite prioriza uma atualização de qualidade elegível, sem depender da postergação habitual.

### Q078 — A

Autopatch facilita aprovação e distribuição gradual de atualizações, conforme licenciamento e requisitos.

### Q079 — C

Hotpatch reduz reinicializações em meses com atualização compatível; existem atualizações de baseline que exigem reinício.

### Q080 — A

Usar configurações Apple suportadas e requisitos de supervisão/versão; não políticas Windows.

### Q081 — D

Gerenciamento Android pode usar restrições de atualização ou FOTA integrado ao fabricante, conforme dispositivos.

### Q082 — C

Delivery Optimization permite compartilhamento de conteúdo entre pares e controle de largura de banda.

### Q083 — B

Relatórios e proteção de compatibilidade ajudam a identificar bloqueios antes de intervenção.

### Q084 — A

A ação de atualização de inteligência do Defender atualiza definições quando o dispositivo consegue comunicar.

## Domínio 4 — Gerenciar e proteger aplicativos

Referências Microsoft Learn para revisão:
- https://learn.microsoft.com/en-us/intune/app-management/protection/configure-quiet-time
- https://learn.microsoft.com/en-us/troubleshoot/mem/intune/app-management/develop-deliver-working-win32-app-via-intune
- https://learn.microsoft.com/en-us/mem/intune/apps/apps-win32-supersedence
- https://learn.microsoft.com/intune/device-security/conditional-access-integration/app-based-policies
- https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant
- https://learn.microsoft.com/en-us/intune/intune-service/

### Q004 — C

MAM com políticas de proteção de aplicativo protege dados em apps compatíveis sem exigir inscrição MDM (em plataformas e aplicativos suportados). Compliance de dispositivo exige gerenciamento adequado do dispositivo.

### Q009 — C

Em aplicativos móveis compatíveis, políticas de proteção de aplicativos (MAM) restringem a transferência e armazenamento de dados corporativos sem enrollment MDM obrigatório.

### Q013 — 1-C; 2-B; 3-A

MAM restringe dados nos aplicativos suportados; Compliance verifica estado/criptografia do dispositivo; Baselines distribuem configurações recomendadas. É uma associação, não múltipla escolha simples.

### Q085 — B → D → A → C

O pacote precede a criação e parametrização; a atribuição inicia implantação e o relatório confirma o resultado.

### Q086 — A

Código de saída não basta; a detecção confirma presença conforme regra de arquivo, registro, MSI ou script.

### Q087 — 1-D; 2-B; 3-C; 4-A

Requirements determinam aplicabilidade, detection comprova presença, dependencies tratam pré-requisitos e supersedence trata substituição/atualização.

### Q088 — C

Dependência instala pré-requisito antes do app principal conforme configuração.

### Q089 — D

Supersedence substitui/atualiza app; a opção de remoção depende do instalador.

### Q090 — A

Available dá opção de instalar; Required impõe conforme atribuição.

### Q091 — B

System context permite instalação com permissões da máquina e Required inicia implantação.

### Q092 — C

Tipo Store integra catálogo disponível para Windows; confirmar suporte e contexto.

### Q093 — D

Quiet Time gerencia notificações de apps suportados em períodos programados; não é controle de acesso.

### Q094 — A

Intune ou Office Deployment Tool permitem selecionar aplicativos e canal de atualização.

### Q095 — C

Admin center do Microsoft 365 Apps gerencia inventário e opções de serviço/atualização do Office.

### Q096 — A

Token sincroniza licenças e metadados de apps Apple; atribuições e licenças definem instalação.

### Q097 — D

Managed Google Play fornece apps públicos e privados para Android Enterprise.

### Q098 — C

Relatórios de implantação e logs mostram falhas, aplicabilidade e detecção.

### Q099 — C e D

MAM diferencia regras de proteção de dados e requisitos de acesso do aplicativo.

### Q100 — B e D

A política MAM deve ser atribuída aos apps e usuários suportados; Conditional Access exige que ela esteja aplicada. Registro Entra por broker de autenticação pode ser necessário, mas não é enrollment MDM. App configuration isolada não impõe estas proteções.


### Q101 — D

App configuration fornece parâmetros ao app compatível; app protection regula dados/acesso.

### Q102 — C

Selective wipe remove dados corporativos de apps suportados quando recebem a solicitação.

## Domínio 5 — Otimizar operações

Referências Microsoft Learn para revisão:
- https://learn.microsoft.com/en-us/intune/device-security/compliance/custom-settings
- https://learn.microsoft.com/en-us/intune/device-management/tools/deploy-remediations
- https://learn.microsoft.com/en-us/graph/overview
- https://learn.microsoft.com/en-us/graph/paging
- https://learn.microsoft.com/en-us/graph/throttling
- https://learn.microsoft.com/en-us/intune/advanced-analytics/device-query
- https://learn.microsoft.com/en-us/intune/copilot
- https://learn.microsoft.com/en-us/intune/intune-service/

### Q103 — B

Permissão de leitura de dispositivos gerenciados limita o escopo; consentimento e identidade de execução são necessários.

### Q104 — A e B

Identidade de workload e privilégio mínimo reduzem exposição; consentimento administrativo deve ser governado.

### Q105 — D

nextLink retorna continuação opaca; seguir URL fornecida ou usar paginação SDK apropriada.

### Q106 — A

429 indica throttling; espera e repetição controlada evitam agravar limites.

### Q107 — D e E

Custom compliance usa descoberta e regras JSON para avaliar resultados, não corrigir estado.

### Q108 — C

Copilot apoia investigação e decisão, mas recomendações precisam validação e permissões.

### Q109 — D

Correlação e triagem ajudam distinguir ameaça real de atividade legítima; escolher resposta autorizada.

### Q110 — A

Device query usa propriedades e operadores suportados; consultas não são comandos de alteração do dispositivo.

### Q111 — B

Device query fornece consulta sob demanda do endpoint, condicionada a conectividade, licença e permissões.

### Q112 — C

Relatórios permitem segmentar e exportar dados; respeitar autorização e privacidade.

### Q113 — D

Startup performance monitora experiência de inicialização em dispositivos elegíveis.

### Q114 — A

Application reliability relaciona falhas, uso e impacto, permitindo priorização.

### Q115 — B → D → A → C

O teste local antecede criação do pacote e atribuição; detector retorna exit 1 para indicar necessidade de correção. Validar resultados antes de ampliar.

### Q116 — A

Idempotência e detecção confiável tornam execução recorrente segura e observável.

### Q117 — D

Service health verifica interrupções e avisos; correlacionar alcance com incidente.

### Q118 — C

Message center divulga mudanças planejadas; service health é voltado a ocorrências e disponibilidade.

### Q119 — B

Alertas e monitoramento identificam desvios, com escalonamento e análise antes de resposta; verificar capacidade disponível.

### Q120 — A

Comparação de indicadores e população estável mede efeito e identifica falhas restantes.


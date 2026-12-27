# Laboratório de Active Directory — Rotina de Suporte N1

Laboratório prático de Active Directory Domain Services montado para treinar
a rotina real de um analista de suporte N1: criar contas, organizar usuários
em grupos, resetar senha, desbloquear conta e aplicar política de grupo.

## Ambiente

- Windows Server 2025 Evaluation em máquina virtual (VirtualBox)
- Servidor: SRV-DC01, controlador de domínio
- Domínio: `empresa.local` (nova floresta, DNS e Global Catalog)
- Ferramentas: Server Manager, Active Directory Users and Computers
  (`dsa.msc`) e Group Policy Management (`gpmc.msc`)

## Estrutura criada

- Unidades Organizacionais: `Usuarios`, `grupos` e `computadores` —
  separando pessoas, grupos e máquinas em vez de deixar tudo no contêiner
  padrão `Users`.
- Grupos de segurança (escopo Global): `suporte N1`, `FINANCEIRO`,
  `Comercial` e `Marketing`, com os usuários de cada área como membros.
  Acesso se concede ao grupo, não pessoa por pessoa.
- 8 contas de usuário com logon no padrão `nome.sobrenome` e senha
  temporária com troca obrigatória no primeiro logon — quem define a senha
  definitiva é o dono da conta, não o suporte.

![Estrutura do domínio empresa.local com as UOs e os usuários](prints/01-estrutura-dominio.png)

![Grupos de segurança na UO grupos](prints/02-grupos.png)

## Rotinas de chamado praticadas

| Chamado típico | O que foi feito no lab |
|---|---|
| "Preciso de um acesso novo" | Criação de usuário na UO certa e inclusão no grupo da área |
| "Esqueci minha senha" | Reset com senha temporária e troca obrigatória no próximo logon |
| "Minha conta bloqueou" | Desbloqueio pela aba Account do usuário no ADUC |
| "Padronizar o papel de parede" | GPO nova vinculada à UO `Usuarios`, sem editar a Default Domain Policy |

Regras aplicadas no atendimento: verificar a identidade de quem pede reset,
nunca pedir a senha atual do usuário e registrar o que foi alterado.

![Reset de senha confirmado na tela](prints/05-reset-senha.png)

## Política de grupo (GPO)

A `GPO-PAPEL DE PAREDE` foi criada e vinculada à UO `Usuarios` (Link
Enabled, status Enabled), com a configuração Desktop Wallpaper ativa em
User Configuration. A Default Domain Policy ficou intacta: política de
teste nunca vai na política padrão do domínio.

![GPO vinculada à UO Usuarios](prints/03-gpo-vinculada.png)

### Validação por simulação (Group Policy Modeling)

Antes de qualquer cliente entrar no domínio, a GPO foi validada com o
Group Policy Modeling para uma usuária da UO `Usuarios`. O relatório
mostra Desktop Wallpaper **Enabled** (estilo Fill), **Winning GPO** =
`GPO-PAPEL DE PAREDE`, a GPO na lista de **Applied GPOs** com Link
Location `empresa.local/Usuarios` e a lista de **Denied GPOs** vazia —
ou seja, a política alcança quem está na UO, com a configuração certa.

![Validação da GPO no Group Policy Modeling](prints/04-gpo-validada-modeling.png)

Limite honesto: nenhuma máquina cliente ingressou no domínio ainda, então
o efeito visual da GPO ainda não foi visto num logon real. A validação
acima é por simulação; o teste em cliente é o próximo passo.

## O que aprendi

- UO organiza e recebe política de grupo; quem concede permissão é o
  grupo. As pastas padrão `Users` e `Computers` são contêineres e não
  aceitam GPO — por isso criamos nossas próprias UOs.
- A diferença entre grupo de segurança (concede acesso) e grupo de
  distribuição (só lista de e-mail), e por que o escopo Global é o padrão
  para organizar quem acessa o quê dentro do domínio.
- Reset de senha e desbloqueio são chamados diferentes: reset gera senha
  temporária nova; desbloqueio só destrava a conta, sem mexer na senha.
- GPO de usuário vale para quem está na UO vinculada, não para a máquina,
  e se vincula no menor alcance possível em vez de no domínio inteiro.
- Avisos na promoção do domínio que são normais em laboratório (delegação
  de DNS) e o que em produção seria obrigatório corrigir (IP estático no
  controlador de domínio).

## Próximos passos

- Fixar o IP do controlador de domínio e ingressar uma máquina cliente,
  para validar a GPO num logon real.
- Repetir as rotinas pelo PowerShell (`New-ADUser`, `Add-ADGroupMember`,
  `Unlock-ADAccount`, `Set-ADAccountPassword`).
- Desativar e reativar conta (simulando desligamento e retorno) e mover
  usuário entre UOs com troca de grupo (transferência de departamento).
- Configurar DHCP no servidor.

## Projetos relacionados

- Laboratório de service desk com GLPI: chamados, escalonamento N1 para N2
  e base de conhecimento.
- Treino de atendimento N1 no ServiceDesk Simulator, com certificado
  First Line Support concluído.

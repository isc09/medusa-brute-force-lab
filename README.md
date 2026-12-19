# Estudo de força bruta com Kali Linux e Medusa

Projeto do bootcamp Santander — Cibersegurança do Zero à Prática (DIO).

> Este trabalho foi desenvolvido na modalidade de estudo teórico prevista no desafio. O ambiente e os resultados apresentados são hipotéticos. Não houve execução de ataques nem validação de credenciais.

## 1. Objetivo

O objetivo deste projeto é entender como falhas na autenticação podem comprometer serviços de rede e aplicações web. O estudo aborda força bruta, password spraying e medidas de prevenção, tomando como referência o Kali Linux, o Medusa, o Metasploitable 2 e o DVWA.

## 2. Ambiente de laboratório proposto

| Componente | Função | Configuração proposta |
|---|---|---|
| Kali Linux | Sistema de auditoria | Máquina virtual |
| Metasploitable 2 | Sistema vulnerável para estudo | Máquina virtual |
| DVWA | Aplicação web educacional | Ambiente de laboratório |
| VirtualBox | Virtualização | Rede Host-Only |
| Medusa | Ferramenta de auditoria de autenticação | Referência conceitual |

A rede Host-Only permite a comunicação entre as máquinas virtuais e o computador hospedeiro sem conectá-las diretamente à rede externa. Como o Metasploitable 2 contém vulnerabilidades intencionais, o isolamento é importante. Uma rede Host-Only não equivale a isolamento completo do hospedeiro.

O reconhecimento de rede tem como finalidade identificar os serviços disponíveis e delimitar o escopo de uma auditoria. O Nmap é uma ferramenta relacionada a essa etapa. Neste trabalho, não foram realizadas varreduras nem atribuídos endereços IP a máquinas reais.

## 3. Wordlists

Uma wordlist é uma lista de valores candidatos. Em auditorias de autenticação, pode representar nomes de usuários ou senhas. O tamanho da lista não garante que uma credencial seja encontrada.

Os arquivos abaixo contêm apenas identificadores simbólicos para representar os dados em um exemplo de documentação. Não contêm credenciais de acesso e não são listas destinadas à execução de ataques.

- [`users.txt`](wordlists/users.txt): identificadores de três contas fictícias.
- [`passwords.txt`](wordlists/passwords.txt): identificadores de três categorias fictícias de senha, sem valores de senha reais.

## 4. Cenários estudados

### 4.1 Força bruta em FTP

O FTP é um protocolo utilizado para transferência de arquivos. Na sua forma tradicional, não oferece criptografia para proteger as credenciais durante a comunicação.

A força bruta consiste em realizar tentativas de autenticação com diferentes combinações. Um ataque baseado em dicionário, por sua vez, utiliza uma lista de valores candidatos. O Medusa é uma ferramenta de auditoria que oferece suporte a diferentes serviços de autenticação.

No cenário hipotético, um servidor com controles insuficientes recebe várias solicitações de login inválidas. O risco analisado é a possibilidade de acesso indevido a arquivos caso uma credencial fraca seja comprometida.

**Resultado esperado da defesa:** registrar as falhas, limitar novas tentativas e emitir um alerta quando houver atividade anormal.

### 4.2 Autenticação web — DVWA

O DVWA é uma aplicação desenvolvida para o aprendizado de segurança web. Seus níveis de segurança permitem estudar a diferença entre implementações vulneráveis e implementações com controles adicionais.

Um formulário de login precisa verificar a identidade do usuário, proteger a sessão e impedir que tentativas repetidas comprometam uma conta. O uso de HTTPS protege a comunicação, mas não impede, por si só, tentativas automatizadas de autenticação.

No cenário hipotético, uma aplicação recebe solicitações repetidas com credenciais inválidas. Sem limitação de tentativas, esse comportamento pode continuar sem uma resposta adequada do sistema.

**Resultado esperado da defesa:** limitar a frequência de solicitações, apresentar mensagens de erro genéricas e registrar eventos suspeitos.

### 4.3 Password spraying e enumeração em SMB

O SMB é utilizado principalmente para compartilhamento de arquivos e outros recursos em rede. A enumeração de usuários consiste na identificação de contas existentes em um sistema. A exposição desnecessária dessas informações aumenta o risco de ataques contra a autenticação.

O password spraying diferencia-se da força bruta tradicional por envolver uma mesma senha candidata em diversas contas. Por isso, monitorar somente falhas individuais de cada usuário pode ser insuficiente.

No cenário hipotético, o sistema registra falhas de autenticação em contas distintas. A análise defensiva considera o conjunto desses eventos, e não apenas cada conta isoladamente.

**Resultado esperado da defesa:** correlacionar eventos de autenticação, restringir o acesso ao SMB e investigar padrões suspeitos.

## 5. Resultados simulados e análise

A tabela representa dados inventados para ilustrar a leitura de registros de segurança. Os números não foram coletados em máquinas virtuais.

| Serviço | Falhas hipotéticas | Contas envolvidas | Acessos confirmados | Resposta defensiva proposta |
|---|---:|---:|---:|---|
| FTP | 12 | 1 | 0 | Alerta de falhas repetidas |
| Web | 18 | 1 | 0 | Limitação de solicitações |
| SMB | 9 | 3 | 0 | Correlação de eventos entre contas |

A diferença mais importante entre os cenários está na distribuição das falhas. No FTP e na aplicação web, os exemplos concentram eventos em uma conta. No SMB, as falhas aparecem em contas diferentes. Um sistema de monitoramento deve considerar ambos os padrões.

A ausência de acessos confirmados não comprova que um serviço seja seguro. Neste estudo, nenhum acesso foi testado ou validado.

## 6. Medidas de mitigação

| Serviço | Medidas recomendadas |
|---|---|
| FTP | Preferir SFTP ou FTPS, restringir acesso por firewall, desativar acesso anônimo desnecessário e monitorar falhas de login. |
| Web | Aplicar limitação de tentativas, autenticação multifator quando disponível, HTTPS, proteção de sessões e armazenamento seguro de senhas. |
| SMB | Desativar SMBv1 quando presente, segmentar a rede, revisar permissões de compartilhamento e monitorar falhas em múltiplas contas. |

Além das medidas específicas, é importante utilizar senhas longas e exclusivas, manter os sistemas atualizados e aplicar o princípio do menor privilégio. Bloqueios temporários devem ser planejados para não causar indisponibilidade indevida de contas legítimas.

## 7. Conclusão

O estudo mostra que a segurança da autenticação depende tanto das credenciais quanto da configuração dos serviços. Uma senha forte ajuda, mas não substitui o monitoramento, a limitação de tentativas e o controle de acesso. Também fica evidente a importância de analisar os registros de diferentes contas em conjunto, principalmente em ambientes de rede.

A principal contribuição deste projeto é relacionar os conceitos de ataque às medidas de defesa. A execução prática em máquinas virtuais fica como uma etapa futura de aprofundamento.

## 8. Referências para estudo

- [Kali Linux](https://www.kali.org/)
- [Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [DVWA](https://github.com/digininja/DVWA)
- [Nmap — Manual oficial](https://nmap.org/book/)
- [VirtualBox — Documentação](https://www.virtualbox.org/wiki/Documentation)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

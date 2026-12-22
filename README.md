---

## 📌 Continuidade do Projeto — Etapas e Repasses

Documentação do laboratório com **Rocky Linux, VirtualBox, BIND e Apache HTTPS**, organizada por etapas e responsáveis para que cada integrante continue a VM recebida do anterior.

**Os certificados e os checkpoints das etapas 3 a 7 publicados aqui pertencem exclusivamente à opção A — CA interna/privada.**

> **Atualização da rede:** a instalação inicial foi documentada em Bridge. A partir da etapa 2, o laboratório passou a usar **NAT + Host-Only**, com servidor **192.168.20.50/24**. Para continuar as VMs das etapas 2, 3 ou 4, siga a configuração vigente detalhada abaixo.

---

## 🧭 Comece por aqui

| Sua situação | Próximo passo |
| :--- | :--- |
| Vai instalar desde o início | Leia o [guia inicial](01-guia_inicial_vm_rocky_linux_9_9_grupo_2.txt) e depois a [configuração de rede](02-Configura%C3%A7%C3%A3o%20da%20rede.txt). |
| Recebeu a VM da etapa 3 | Confira o [repasse do certificado](03-dominio_e_certificado_resumo.txt) e continue na [etapa 4 — BIND](04-bind_e_zonas_dns_resumo.txt). |
| Recebeu a VM da etapa 4 | Confira IP, hostname e DNS; depois siga para a **etapa 5 — Apache básico HTTP**, de Marcos. |
| Recebeu a VM da etapa 5 | Confira o [repasse HTTP](05-apache_http_repasse.txt) e siga o [roteiro da etapa 6](06-virtualhost_apache_resumo.txt). |
| Recebeu a VM da etapa 6 | Preserve o checkpoint e use um clone completo para a [etapa 7 — HTTPS](07-ssl_e_https_resumo.txt). |
| Recebeu a VM da etapa 7 | Não reinstale nem reemita a CA; execute a [etapa 8 — Daniel](08-testes_finais_e_validacao.txt), incluindo testes após reiniciar. |
| Precisa reproduzir ou conferir uma configuração | Os TXTs das etapas 3, 4, 6, 7 e 8 incluem resumo, comandos completos, ambiente de execução, arquivos e critérios de validação. |

Não execute um TXT inteiro como script. Copie cada campo no ambiente indicado: Rocky, Windows ou Mint. Envie `sudo -i` sozinho e aguarde o prompt root antes do próximo campo.

---

## 🗂️ Divisão das Oito Etapas e Responsáveis

| Etapa | Responsável | Entrega | Material nesta branch |
| :--- | :--- | :--- | :--- |
| **1. Base da VM e pacotes** | Ítalo | Rocky 9.9, atualização e EPEL | [Guia inicial](01-guia_inicial_vm_rocky_linux_9_9_grupo_2.txt); base concluída no repasse. |
| **2. Rede e IP fixo** | Matheus e Marcos Rezende | NAT + Host-Only, IP fixo e hostname | [Roteiro de rede](02-Configura%C3%A7%C3%A3o%20da%20rede.txt); rede concluída no repasse. |
| **3. Domínio e certificado** | Ítalo | CA interna, certificado do servidor, SAN e CRL | [Roteiro da opção A](03-dominio_e_certificado_resumo.txt) e checkpoint da VM. |
| **4. BIND e zonas DNS** | Ítalo | DNS direto/reverso, permissões, firewall e testes | [Roteiro BIND](04-bind_e_zonas_dns_resumo.txt); validação registrada no Rocky e no Windows. |
| **5. Apache básico — HTTP** | Marcos | `httpd`, página por IP e firewall HTTP | [Repasse observado da VM 5](05-apache_http_repasse.txt) e link do checkpoint; não é reconstrução da instalação feita pelo Marcos. |
| **6. Domínio no Apache — VirtualHost** | Sérgio | `ServerName`, diretório, página e logs | [Passo a passo 6](06-virtualhost_apache_resumo.txt); validado no Rocky e Windows. |
| **7. SSL e HTTPS** | Sérgio | `mod_ssl`, certificado, CRL e redirecionamento | [Passo a passo 7](07-ssl_e_https_resumo.txt); testes e firewall aprovados no relato. |
| **8. Testes finais e validação** | Daniel | DNS, HTTPS confiável, reinício e evidências | [Roteiro e resultados 8](08-testes_finais_e_validacao.txt); validação técnica Rocky/Windows aprovada antes e depois do reboot. [VM final disponível](https://drive.google.com/file/d/1Ia47iLwdFgXZtIIoA0LP9YLIKwlI-Yv2/view?usp=sharing); prints da apresentação a organizar. |

Esse quadro descreve a documentação e os repasses disponíveis na `main`, não uma auditoria do conteúdo das VMs exportadas.

---

## 📄 Arquivos Disponíveis

| Arquivo | Conteúdo |
| :--- | :--- |
| [01-guia_inicial_vm_rocky_linux_9_9_grupo_2.txt](01-guia_inicial_vm_rocky_linux_9_9_grupo_2.txt) | Materiais de instalação, especificações da base e preparação com DNF. |
| [02-Configuração da rede.txt](02-Configura%C3%A7%C3%A3o%20da%20rede.txt) | Justificativa de NAT + Host-Only, perfis NetworkManager, hostname e histórico inicial do DNS. |
| [03-dominio_e_certificado_resumo.txt](03-dominio_e_certificado_resumo.txt) | Opção A: CA, chave/CSR, certificado com CDP, banco/CRL, comandos, arquivos e link da VM. |
| [04-bind_e_zonas_dns_resumo.txt](04-bind_e_zonas_dns_resumo.txt) | BIND, configuração candidata, zonas, firewall, testes e link da VM. |
| [05-apache_http_repasse.txt](05-apache_http_repasse.txt) | Link da VM de Marcos e diagnóstico do estado recebido: Apache ativo, pasta vazia e HTTP 403 por ausência de index. |
| [06-virtualhost_apache_resumo.txt](06-virtualhost_apache_resumo.txt) | Página HTTP, VirtualHost, comandos, justificativas, testes e checkpoint 6. |
| [07-ssl_e_https_resumo.txt](07-ssl_e_https_resumo.txt) | Recuperação do certificado vazio, CA preservada, CRL, Apache HTTPS, firewall, clientes e checkpoint 7. |
| [08-testes_finais_e_validacao.txt](08-testes_finais_e_validacao.txt) | Roteiro de Daniel: evidências, servidor, Windows/Mint, navegador e validação após reiniciar. |

Os nomes `*_resumo.txt` foram mantidos, mas os arquivos **também contêm os comandos completos e os caminhos dos arquivos**.

Os PDFs, HTMLs com botões Copiar e scripts clientes mencionados nos TXTs **ainda não estão publicados nesta branch**. Para seguir o conteúdo disponível aqui, use os próprios campos dos TXTs. Os OVAs ficam nos serviços de download, fora do Git.

---

## 🌐 Rede Vigente do Laboratório — NAT + Host-Only

| Parâmetro | Valor de referência |
| :--- | :--- |
| Sistema / virtualização | Rocky Linux 9.9 — Blue Onyx / VirtualBox |
| Adaptador 1 | **NAT**, `enp0s3`, DHCP; endereço observado `10.0.2.15/24` |
| Rota padrão | Via NAT; gateway observado `10.0.2.2` |
| Adaptador 2 | **Host-Only**, `enp0s8` |
| IP fixo do servidor | **`192.168.20.50/24`** |
| Host-Only do hospedeiro | **`192.168.20.1/24`** |
| Gateway no Host-Only | Nenhum; `ipv4.never-default yes` |
| Hostname | **`srv.apachehttps.com.br`** |
| Site da opção A | **`www.apachehttps.com.br`** |
| DNS IPv4 da VM após validar o BIND | `127.0.0.1` |
| Firewall no checkpoint 7 | Zona `public`; DNS, HTTP e HTTPS restritos a `192.168.20.0/24`, no estado atual e permanente |

O **NAT fornece saída para a internet**. O **Host-Only permite acesso local entre hospedeiro e VM** com endereço previsível. Esse modelo substituiu o Bridge descrito no guia inicial. Use `192.168.20.x`; a faixa `192.168.56.x` de exemplos anteriores não é a configuração adotada.

Mantenha **apenas uma VM com `.50` ligada por vez**: base e clones conservam o IP manual. Confira os nomes reais de interfaces/perfis e possíveis conflitos de rede ao importar em outro computador.

O roteiro de rede contém comandos históricos. O utilitário correto é `hostnamectl`; para o BIND, siga a **etapa 4**, com escuta em `.50` e ACLs restritas. Não reaplique a permissão DNS geral ou os trechos antigos apenas para repetir o histórico.

---

## 📥 Downloads e Checkpoints por Etapa

| Material | Download | Uso |
| :--- | :--- | :--- |
| Vídeo da instalação | [Google Drive](https://drive.google.com/file/d/1lYspSIUAiEZXiriRxVEtVhO1_cBgjLMY/view) | Referência da etapa 1. |
| Base inicial | [MediaFire — rockylinux.rar](https://www.mediafire.com/file/b76jo08ubjdjo0w/rockylinux.rar/file) | Base do guia inicial; conferir a rede antes de continuar. |
| **Etapa 2 — VM com rede configurada** | [MediaFire — rockylinux.ova](https://www.mediafire.com/file/5ip5aues99ujz0u/rockylinux.ova/file) | Checkpoint informado no roteiro da etapa 2. |
| **Etapa 3 — opção A** | [Google Drive — CA interna/privada](https://drive.google.com/file/d/1e4cImCUl775GHcG4OE2XpUxngd_mBn81/view?usp=sharing) | RAR da VM exportada após domínio/certificado, conforme o repasse. |
| **Etapa 4 — opção A** | [Google Drive — BIND e zonas](https://drive.google.com/file/d/1dVg8s0vzgVzW9PR8xs2gu79acSUfbtBD/view?usp=sharing) | RAR da VM exportada para continuar após a configuração DNS, conforme o repasse. |
| **Etapa 5 — Apache** | [Google Drive — Instalação Apache](https://drive.google.com/file/d/13diBJorMyCD6CdT_uc4ldj7tO3fw4qCq/view) | VM recebida de Marcos: Apache instalado; o diagnóstico encontrou pasta do site vazia e resposta HTTP 403. |
| **Etapa 6 — opção A** | [Google Drive — VirtualHost HTTP](https://drive.google.com/file/d/1_Dx_M03ubybJa-j4A8O_yCELmrJIrzwF/view?usp=sharing) | Página e domínio por HTTP validados; ponto de entrada para o clone da etapa 7. |
| **Etapa 7 — opção A** | [Google Drive — HTTPS com CA interna](https://drive.google.com/file/d/1kwhXfsh0laVOPAEY0EdezmJ4wn5Nm29E/view?usp=sharing) | HTTPS, redirecionamento, CRL e firewall validados; ponto de entrada para Daniel. |
| **Etapa 8 — VM final, opção A** | [Google Drive — VM final validada](https://drive.google.com/file/d/1Ia47iLwdFgXZtIIoA0LP9YLIKwlI-Yv2/view?usp=sharing) | Checkpoint final informado pelo grupo após os testes no Rocky e Windows, incluindo reinício. |


**Os checkpoints desta sequência, incluindo as etapas 6, 7 e 8, são da opção A.** Nenhum deles deve ser tratado como VM pronta da opção B. O checkpoint final da etapa 8 está na tabela acima. Os links 5–8 foram informados pelo grupo; nesta atualização não foi possível verificar acesso/download ou inspecionar as VMs exportadas.

Conforme a conferência histórica registrada nos TXTs das etapas 3 e 4 em **22/12/2026 às 01:05 UTC** — **21/12 às 22:05 no fuso -03** — os dois arquivos do Drive permitiram acesso sem login e início de download HTTP 206. Foram lidos somente 1.024 bytes de cada arquivo, com assinatura RAR confirmada. Não houve download integral, extração nem inspeção do OVA interno.

| Checkpoint | Arquivo publicado | Tamanho retornado pelo download |
| :--- | :--- | ---: |
| 3 — A | `Etapa 3 Domínio e certificado do servidor CA INTERNA PRIVADA.rar` | 3.281.649.515 bytes |
| 4 — A | `etapa 4 Servidor BIND e zonas direta e reversa.rar` | 3.299.289.757 bytes |

O Drive exibe aproximadamente **3,1 G** e pode pedir confirmação porque o arquivo é grande demais para sua verificação de vírus. Os demais links foram preservados dos roteiros originais e não fazem parte dessa conferência de download.

---

## 📂 Como Importar e Continuar

1. Escolha o checkpoint da etapa recebida. Quem recebeu a etapa 4 começa pela conferência do DNS e continua no Apache básico.
2. Baixe o arquivo. Para `.rar`, extraia com WinRAR, 7-Zip ou ferramenta compatível e localize o `.ova` informado no repasse.
3. No VirtualBox, use **Arquivo → Importar Appliance**. Se o conteúdo extraído for diferente, confirme com o responsável pelo checkpoint.
4. Ajuste o adaptador 1 para NAT e o adaptador 2 para a rede Host-Only do seu computador; confira `.1/24` no hospedeiro e cabos virtuais conectados.
5. Deixe as outras VMs `.50` desligadas e inicie a importada. Usuário de referência: `aula`. Os dados da base estão no [guia inicial](01-guia_inicial_vm_rocky_linux_9_9_grupo_2.txt); confirme com o responsável se houve mudança no checkpoint.
6. Confira IP, rota, hostname e serviços antes de alterar arquivos. Para reativar perfis de rede, prefira a console do VirtualBox: SSH pode cair.
7. Leia o TXT da etapa recebida, execute os testes e registre as saídas. Continue a próxima parte sem recriar o que já foi entregue e validado.

A base original foi documentada com **4 GB de RAM, 4 vCPUs e disco virtual de 250,09 GB**. São referências daquela imagem; confira os recursos efetivos após a importação e a capacidade do hospedeiro.

---

## 🔐 Certificado e Arquivos para o Repasse

Na opção A, o **certificado do servidor é assinado pela CA interna**. A raiz é autoassinada e precisa ser confiada explicitamente nos clientes; a opção A não oferece confiança pública automática.

| Arquivo/estado | Função |
| :--- | :--- |
| `/root/ca-grupo2/ca.crt` | Certificado público da CA para conferir e importar no cliente. |
| `/root/ca-grupo2/ca.key` | Chave privada da CA, protegida por senha; conservar na administração do laboratório. |
| `/root/ca-grupo2/servidor/apache.key` | Chave privada do Apache. |
| `/root/ca-grupo2/servidor/apache-com-crl.crt` | Certificado final com SAN/CDP previsto no roteiro revisado. |
| `/root/ca-grupo2/servidor/apache-com-crl.ext` | Extensões da emissão final. |
| `/root/ca-grupo2/ca.srl` | Estado de serial da emissão; preservar. |
| `/root/ca-grupo2/revogacao/index.txt` e `crlnumber` | Banco e contador da CRL; preservar sem reinicializar. |
| `/root/ca-grupo2/revogacao/grupo2-ca.crl.pem` | CRL fonte publicada na etapa 7; atualizar e republicar antes de `nextUpdate`. |
| `/etc/named.conf` | Configuração DNS ativa; o arquivo `.grupo2-candidato` pertence ao método revisado de preparação/validação. |
| `/var/named/apachehttps.com.br.zone` | Zona direta do domínio interno. |
| `/var/named/20.168.192.rev` | Zona reversa da rede do laboratório. |

Não gere outra CA nem reinicialize banco/contador por ter importado uma VM pronta. Os TXTs distinguem o roteiro revisado do estado informado do checkpoint; confira os arquivos antes de implantar. Uma emissão anterior pode ter `apache.crt` sem CDP, enquanto o roteiro atualizado usa `apache-com-crl.crt`.

Na etapa 7, a CRL da opção A deve ficar em `http://192.168.20.50/pki/grupo2-ca.crl`, acessível por HTTP sem redirecionamento. Para clientes, distribua somente o certificado público da CA; não adicione chaves privadas nem a senha da CA à documentação do Git.

---

## 🧪 Conferência ao Receber a Etapa 4

Na **VM Rocky**, os comandos abaixo conferem o estado atual; não refazem a configuração:

```bash
ip -4 address
ip route
hostnamectl --static
systemctl is-active named
systemctl is-enabled named
sudo named-checkconf -z
sudo ss -lntup '( sport = :53 )'
dig @192.168.20.50 www.apachehttps.com.br A +time=2 +tries=1
dig @192.168.20.50 www.apachehttps.com.br A +tcp +time=2 +tries=1
dig @192.168.20.50 -x 192.168.20.50 +time=2 +tries=1
```

Esperado: `.50/24`, rota padrão via NAT, hostname `srv.apachehttps.com.br`, `named` ativo/habilitado, zonas válidas e porta 53 em `.50` por UDP/TCP. `www` deve ser CNAME de `srv`, com A `.50`; o PTR retorna `srv.apachehttps.com.br`. As consultas locais devem mostrar `NOERROR` e resposta autoritativa (`aa`).

No **Windows 11 hospedeiro**, em outro PowerShell **fora do SSH**:

```powershell
nslookup www.apachehttps.com.br 192.168.20.50
nslookup 192.168.20.50 192.168.20.50
Resolve-DnsName www.apachehttps.com.br -Server 192.168.20.50 -Type A -DnsOnly -TcpOnly
```

No **Linux Mint hospedeiro**, com `dig` disponível, no terminal **fora do SSH**:

```bash
dig @192.168.20.50 www.apachehttps.com.br A +time=2 +tries=1
dig @192.168.20.50 www.apachehttps.com.br A +tcp +time=2 +tries=1
dig @192.168.20.50 -x 192.168.20.50 +time=2 +tries=1
```

Escolha o sistema do hospedeiro; não é necessário ter ambos. São consultas a um DNS explícito: confirmam acesso ao BIND, mas não configuram a resolução normal do sistema nem comprovam HTTP/HTTPS. O histórico da etapa 4 registra aprovação no Rocky e no Windows; Mint é roteiro complementar até haver registro de execução.

Se aparecer `recursion redefined`, não avance: confira duplicações e mantenha `directory "/var/named";`. Serviço antigo ativo não prova que uma configuração nova foi aplicada. A etapa 4 traz backup e validação do candidato antes da substituição.

## 🧪 Estado Validado nas Etapas 6 e 7

A etapa 6 foi executada sobre a VM recebida de Marcos: a rede e o BIND estavam corretos, mas `/var/www/html` estava vazio. O log `AH01276` explicou os HTTP 403. Após criar a página e o VirtualHost em `/etc/httpd/conf.d/grupo2-http.conf`, o acesso pelo IP e pelo domínio retornou **200** no Rocky e no Windows.

Na etapa 7 foi encontrado `apache-com-crl.crt` com **0 bytes**. A CA e as chaves foram conferidas e preservadas; o certificado foi assinado em arquivo temporário, validado e registrado no banco. Não houve criação de outra CA nem reinicialização de banco/contadores. O [TXT 7](07-ssl_e_https_resumo.txt) separa a recuperação histórica das verificações para quem recebe a VM pronta.

| Dado do checkpoint 7 | Valor registrado |
| :--- | :--- |
| Certificado do servidor | `/etc/pki/tls/certs/grupo2-apache.crt` |
| Chave privada do servidor | `/etc/pki/tls/private/grupo2-apache.key`, root:root, modo 600 |
| CA pública para cliente | `/etc/pki/tls/certs/grupo2-ca.crt` |
| SHA-256 do arquivo da CA | `8129239e65400c647a5d6f848bd0a6acaab06e8b19573816bb429b1803ed2377` |
| Serial do servidor | `113D9E55D31EF22043660A8147B2988930C87BFC` |
| Validade do servidor | 22/12/2026 17:42:30 UTC a 22/12/2027 17:42:30 UTC |
| CRL pública | `http://192.168.20.50/pki/grupo2-ca.crl` |
| Prazo da CRL atual | **21/01/2027 às 17:44:18 UTC**; renovar e republicar antes desse limite |

Os testes registrados em **22/12/2026 às 18:05:07 UTC** confirmaram `Syntax OK`, serviços ativos/habilitados, HTTPS **200**, HTTP **301 → 200**, CRL **200** com `application/pkix-crl` e regras de firewall restritas atuais/permanentes. Chrome e Firefox acessaram após confiar na CA atual. No Firefox houve erro de assinatura antes da importação dessa CA; CAs antigas com mesmo nome exigem conferir a identidade, não apenas o nome.

A validação após reiniciar e a execução no Mint **ainda não foram comprovadas neste relato**. O checkpoint 7 está pronto para Daniel realizar a etapa 8; isso não equivale à aprovação automática de toda a matriz de aceite.

---

## ✅ Como Daniel Executa a Etapa 8

1. Importe a VM 7, confira NAT + Host-Only e mantenha as outras `.50` desligadas.
2. Siga as seções **1 a 4** do [TXT 8](08-testes_finais_e_validacao.txt) no Rocky: registre evidências, confira serviços, DNS, TLS, firewall e a CRL efetivamente baixada.
3. Escolha o cliente: seção **5 para Windows 11** ou **6 para Linux Mint**. Importar a CA exige conferir o hash e, no Windows, PowerShell como Administrador. Os testes são feitos fora do SSH.
4. Confira o navegador sem alerta e registre os resultados anteriores ao reinício.
5. Execute o reinício planejado da seção **7**, reconecte e repita os testes do servidor e do cliente. Não iniciar serviços manualmente para mascarar falha no boot.
6. Preencha a matriz da seção **8** com resultados reais e reúna prints. Somente então declare a validação final e exporte a VM desligada.

Os TXTs são documentação com blocos copiáveis, não instaladores para executar de uma vez. Não rodar novamente a emissão do certificado para fazer os testes. Não incluir senhas/chaves nos prints ou no Git.


### 📝 Acompanhamento da Etapa 8

Em **22/12/2026 às 19:36:14 UTC**, o bloco inicial foi aprovado pelas saídas enviadas: relógio, rede, serviços, sintaxe Apache/BIND, portas e firewall atual/permanente. O [TXT 8](08-testes_finais_e_validacao.txt) registra os resultados na seção 11. A etapa permanece **em andamento**; a desconexão SSH inicial não foi considerada prova de reinício. Os testes desta rodada de TLS/CRL, DNS, cliente e persistência ainda serão executados.


O bloco 2 da etapa 8 também foi aprovado pelas saídas enviadas: certificado do servidor com SAN/CDP corretos, assinatura da CRL válida, verificação explícita de revogação/hostname `OK` e hash da CA correspondente. O registro está na seção 12 do TXT 8; a CRL publicada, os testes do cliente e a repetição após reinício ainda estão pendentes nesta rodada.


O bloco 3 também foi aprovado: DNS autoritativo UDP/TCP e reverso, resolução normal, HTTPS200, HTTP301→200 e CRL HTTP200. A CRL foi baixada, teve sua assinatura verificada e foi comparada com a fonte: conteúdo igual (seção 13 do TXT 8). A etapa continua em andamento, aguardando cliente e repetição após reinício.


O bloco 4 no Windows 11/PowerShell 5.1 foi aprovado antes do reinício (19:41 UTC): DNS normal, direto/reverso e por TCP, conexão TCP443, HTTPS200, HTTP301→200 e CRL200. A transcrição foi salva em `Documents\Grupo2-Etapa8\antes-reinicio.txt`. Restam o reinício planejado e a repetição dos testes; a etapa 8 continua em andamento. As seções 14 e 15 do TXT 8 registram resultados e próximos comandos.


O reinício planejado foi comprovado em **22/12/2026 às 19:46:10 UTC**: o identificador de boot mudou e `named`/`httpd` retornaram ativos e habilitados, sem comandos manuais de início no trecho apresentado. A seção 16 do TXT 8 registra os identificadores e horários. Restam os testes funcionais após esse boot no servidor e no Windows; a etapa permanece em andamento.


Após o reinício, os testes do servidor enviados às **19:48 UTC** também passaram: rede, configurações, firewall, DNS direto TCP/reverso, resolução normal, certificado com CRL, HTTPS200, HTTP301→200 e CRL baixada/assinada igual à fonte. Falta enviar a consulta direta UDP dessa rodada e os testes do Windows/navegadores após boot (seção 17 do TXT 8).


Os testes do **Windows após reiniciar** também passaram às **19:49:58 UTC**: DNS normal e explícito/TCP, acesso TCP443, HTTPS200, HTTP301→200 e CRL200, com transcrição salva. A seção 18 do TXT 8 registra esses resultados. Para fechar o registro, faltam a saída específica do DNS direto UDP pós-boot e a confirmação individual dos dois navegadores; prints e exportação final seguem como entrega do grupo.


### ✅ Consolidação da Etapa 8 — 22/12/2026

**Validação técnica Rocky + Windows concluída pelas saídas enviadas**, com reinício comprovado, serviços automáticos, DNS direto UDP/TCP/reverso, TLS/CRL, HTTPS200, HTTP301→200, CRL publicada validada e firewall restrito. A consulta direta UDP final passou às **19:51:37 UTC**, e o usuário relatou acesso ao site após boot. Veja a seção19 do [TXT8](08-testes_finais_e_validacao.txt).

As notas anteriores de andamento são históricas. Restam organizar os prints da apresentação (identificando cada navegador), encerrar/salvar os registros. O link da VM final foi acrescentado à tabela de downloads. A [VM final da etapa 8](https://drive.google.com/file/d/1Ia47iLwdFgXZtIIoA0LP9YLIKwlI-Yv2/view?usp=sharing) foi disponibilizada pelo grupo; Mint não foi executado. Renovar e republicar a CRL antes de **21/01/2027 às 17:44:18 UTC**.

# 🚀 Grupo 2: Servidor Apache com HTTPS (Rocky Linux 9.9)

Este repositório reúne a documentação, os arquivos de referência e as instruções de configuração inicial da Máquina Virtual (VM) utilizada no laboratório de implementação do servidor **Apache com HTTPS** no **Rocky Linux 9.9**.

![Rocky Linux](https://img.shields.io/badge/OS-Rocky_Linux_9.9-10B981?style=for-the-badge&logo=rockylinux&logoColor=white)
![VirtualBox](https://img.shields.io/badge/Hypervisor-VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white)
![Apache](https://img.shields.io/badge/Service-Apache_HTTPS-D22128?style=for-the-badge&logo=apache&logoColor=white)

---

## 👥 Integrantes do Grupo
* **Sérgio** *(Responsável)*
* **Marcos Rezende**
* **Matheus**
* **Daniel**
* **Marcos**
* **Ítalo**

---

## 📥 Links para Download e Materiais

| Material | Descrição | Link |
| :--- | :--- | :--- |
| 🎥 **Vídeo de Instalação** | Demonstração passo a passo da instalação do sistema | [Acessar no Google Drive](https://drive.google.com/file/d/1lYspSIUAiEZXiriRxVEtVhO1_cBgjLMY/view) |
| 💻 **Máquina Virtual (VM)** | Arquivo compactado (`.rar`) da VM exportada | [Baixar no MediaFire](https://www.mediafire.com/file/b76jo08ubjdjo0w/rockylinux.rar/file) |

---

## 🔐 Credenciais de Acesso do Sistema

Para acessar a máquina virtual após a importação, utilize as credenciais abaixo:

* **Usuário:** `aula`
* **Senha:** `qwer1234`

---

## ⚙️ Especificações da Máquina Virtual (VirtualBox)

Para replicar exatamente o ambiente utilizado neste laboratório (ou conferir os parâmetros após importar a VM), utilize as configurações abaixo:

| Categoria | Parâmetro | Valor Configurado |
| :--- | :--- | :--- |
| **Geral** | Nome | `rockylinux` |
| | Sistema Operacional | Red Hat (64-bit) — ISO Rocky Linux 9.9 |
| **Sistema** | Memória Principal (RAM) | `4096 MB` (4 GB) |
| | Processadores | `4 vCPUs` |
| **Armazenamento** | Controladora SATA (Porta 0) | `rockylinux.vdi` (Normal, 250,09 GB) |
| **Rede** | Adaptador 1 | Intel PRO/1000 MT Desktop |
| | Modo de Conexão | **Modo Bridge** *(permite receber IP da rede local e acessar pelo navegador do host)* |

---

## 🛠️ Preparação Inicial do Sistema (Já Executado)

Na VM disponibilizada, os seguintes comandos **já foram executados** após o login com o usuário `aula` para elevar privilégios (`root`), atualizar os pacotes do sistema e habilitar o repositório extra (`epel-release`):

```bash
# Elevar privilégios para root
sudo -s

# Atualizar todos os pacotes do sistema
dnf update -y

# Instalar o repositório extra (EPEL)
dnf install -y epel-release
```

---

## 📂 Como importar a VM no VirtualBox (Resumo)
1. Baixe o arquivo `rockylinux.rar` pelo link do MediaFire acima.
2. Extraia o conteúdo utilizando WinRAR, 7-Zip ou similar.
3. Abra o **VirtualBox**, vá em **Arquivo > Importar Appliance...** (ou adicione o disco `.vdi`/`.vbox` conforme o arquivo extraído).
4. Verifique se a placa de rede está selecionada corretamente em **Modo Bridge** com a interface de rede ativa do seu computador.
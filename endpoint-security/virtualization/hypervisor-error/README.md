# 🖥️ Hypervisor Error — Diagnóstico e resolução de conflito entre KVM e VirtualBox ⚙️

## Objetivo

Investigar e solucionar um erro de inicialização de máquina virtual no Oracle VirtualBox, identificando um conflito de acesso aos recursos de virtualização do processador entre o KVM e o VirtualBox em um ambiente Linux Mint.

## Cenário

Possuo um notebook com sistema operacional Linux Mint e precisava concluir uma atividade prática do curso Cisco Networking Academy — Segurança de Endpoints.

A atividade consistia em importar uma máquina virtual disponibilizada pela Cisco, no formato `.OVA`, para o VirtualBox e inicializá-la.

Durante a inicialização, o VirtualBox apresentou o seguinte erro:

```text
NS_ERROR_FAILURE (0x80004005)

VERR_VMX_IN_VMX_ROOT_MODE

VirtualBox can't operate in VMX root mode.

VT-x is being used by another hypervisor
(VERR_VMX_IN_VMX_ROOT_MODE).
```

## 1. Conceitos estudados

**Virtualização:** tecnologia que permite criar ambientes computacionais virtuais utilizando os recursos de um computador físico.

**KVM (Kernel-based Virtual Machine):** tecnologia de virtualização integrada ao kernel Linux, que permite utilizar o próprio Linux como plataforma para executar máquinas virtuais.

## 2. Investigação e diagnóstico

A mensagem de erro indicava que o VirtualBox não conseguia acessar os recursos de virtualização do processador porque outro hypervisor estava utilizando esses recursos.

O próprio log mencionava o KVM como possível responsável pelo conflito.

Para investigar, utilizei o terminal do Linux Mint e executei:

```bash
lsmod | grep kvm
```

### Entendendo o comando

| Componente | Função |
|---|---|
| `lsmod` | Lista os módulos do kernel que estão carregados. |
| `\|` | Operador pipe: encaminha a saída de um comando para outro. |
| `grep kvm` | Filtra as linhas que contêm a palavra KVM. |

### Resultado obtido

```text
kvm_intel             487424  0
kvm                  1425408  1 kvm_intel
irqbypass              12288  1 kvm
```

### Interpretação dos módulos

| Módulo | Função |
|---|---|
| `kvm_intel` | Módulo responsável pelo suporte à virtualização KVM em processadores Intel. |
| `kvm` | Módulo principal do KVM, responsável pelas funcionalidades centrais da virtualização no kernel Linux. |
| `irqbypass` | Módulo auxiliar do kernel que permite otimizar o encaminhamento de interrupções em determinados cenários de virtualização. |

### Entendendo as colunas do resultado

A saída do `lsmod` apresenta três colunas:

| Coluna | Significado |
|---|---|
| Module | Nome do módulo carregado. |
| Size | Tamanho do módulo em memória, em bytes. |
| Used by | Quantidade de referências de uso e módulos que dependem dele. |

No resultado obtido:

- `kvm_intel` apresenta 0 referências de uso registradas.
- `kvm` apresenta 1 referência, relacionada ao módulo `kvm_intel`.
- `irqbypass` apresenta 1 referência de uso.

A presença desses módulos confirmou que os componentes do KVM estavam carregados no kernel.

### Causa identificada

O KVM estava utilizando a infraestrutura de virtualização do processador (Intel VT-x), gerando um conflito com o VirtualBox durante a inicialização da máquina virtual.

## 3. Resolução do problema

### Etapa 1 — Desativar temporariamente os módulos KVM

Com o VirtualBox completamente fechado, executei:

```bash
sudo modprobe -r kvm_intel
```

**Explicação do comando:**

| Componente | Função |
|---|---|
| `sudo` | Executa o comando com privilégios administrativos. |
| `modprobe` | Gerencia o carregamento e a remoção de módulos do kernel, considerando suas dependências. |
| `-r` | Solicita a remoção de um módulo. |
| `kvm_intel` | Módulo de virtualização específico para processadores Intel. |

O comando solicitou ao Linux a remoção temporária do módulo `kvm_intel`.

Essa operação não desinstala o KVM. Os módulos podem ser carregados novamente.

### Etapa 2 — Verificar a remoção dos módulos

Para confirmar que os módulos relacionados ao KVM foram descarregados, executei novamente:

```bash
lsmod | grep kvm
```

**Resultado esperado:** nenhuma linha contendo `kvm`.

### Etapa 3 — Testar a inicialização da máquina virtual

Após a remoção dos módulos, abri novamente o VirtualBox e iniciei a máquina virtual `CSE-LABVM`.

**Resultado:** a inicialização ocorreu com sucesso, solucionando o problema identificado.

## 4. Habilidades praticadas

- Diagnóstico de erros de virtualização.
- Utilização do terminal Linux.
- Consulta e interpretação de módulos do kernel.
- Identificação de conflitos entre hypervisors.
- Gerenciamento de módulos do kernel com `modprobe`.
- Troubleshooting em ambiente Linux.

## 5. Ferramentas e tecnologias

| Ferramenta / Tecnologia | Aplicação |
|---|---|
| Linux Mint | Sistema operacional host. |
| Oracle VirtualBox 7.2.20 | Gerenciamento e execução da máquina virtual. |
| KVM | Tecnologia de virtualização integrada ao kernel Linux. |
| Intel VT-x | Recurso de virtualização por hardware do processador. |
| `lsmod` | Consulta de módulos carregados no kernel. |
| `grep` | Filtragem de informações no terminal. |
| `modprobe` | Gerenciamento de módulos do kernel. |

## 6. Resultado

O conflito entre o KVM e o VirtualBox foi identificado e solucionado por meio da remoção temporária do módulo `kvm_intel`.

A máquina virtual disponibilizada pela Cisco foi inicializada com sucesso.

A atividade proporcionou contato prático com diagnóstico de problemas de virtualização, interpretação de logs e gerenciamento de módulos do kernel Linux.

## Evidências

### Log VirtualBox

![Erro_VirtualBox](images/error-virtualbox.png)

### Debug terminal

![Debug_terminal](images/debug-terminal-VB.png)

### Máquina Virtual aberta com sucesso

![sucesso_vm](images/VM-aberta.png)

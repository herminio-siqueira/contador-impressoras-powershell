# 🖨️ Contador de Impressoras — Monitor de Impressoras de Rede via PowerShell

> **Solução automatizada para coletar contadores de páginas, contagem de drum e números de série de impressoras de rede — sem dependências externas, PowerShell puro.**

---

## Sobre o Autor

Desenvolvido por **Herminio Siqueira** — Analista de TI com experiência em ambientes Windows Server, automação e gestão de infraestrutura de TI.

- 🔗 [LinkedIn](https://www.linkedin.com/in/herminio-siqueira-42384a174)
- 🔗 [GitHub](https://github.com/herminio-siqueira)
- 🔗 [E-mail](herminio.dev@gmail.com)

---

## Sobre o Projeto

Este script nasceu de uma necessidade real: **coletar mensalmente os contadores de impressoras para envio às empresas de locação**, sem depender de ferramentas pagas, agentes externos ou acesso manual a cada dispositivo.

A solução utiliza ***web scraping em PowerShell puro*** para extrair os dados diretamente da interface web embutida da impressora — sem bibliotecas SNMP, sem instalação do Net-SNMP.

---

## Funcionalidades

- • Coleta automaticamente o **Page Counter** e o **Drum Count** das impressoras Brother
- • Extrai o **Número de Série** automaticamente via interface web
- • Abre o navegador automaticamente para impressoras Epson (entrada manual para páginas dinâmicas)
- • Exporta os resultados em um **relatório CSV** organizado
- • Detecta o status **Online / Offline / Erro Web** de cada impressora
- • **Zero dependências externas** — PowerShell puro, funciona em qualquer máquina Windows

---

## Modelos Suportados

| Marca | Série | Método |
|-------|-------|--------|
| Brother | DCP / MFC | Automático (web scraping HTTP) |
| Epson | EcoTank série L | Semiautomático (navegador + entrada manual) |

---

## Estrutura do Projeto

```
contador-impressoras-powershell/
│
├── Contador-Impressoras.ps1   # Script principal
├── Contador-Impressoras.bat   # Atalho de execução (duplo clique para rodar)
└── README.md                  # Documentação
```

---

## Como Usar

**1.** Clone ou baixe este repositório

**2.** Edite a lista `$impressoras` no arquivo `Contador-Impressoras.ps1` com os IPs das suas impressoras:

```powershell
$impressoras = @(
    [PSCustomObject]@{ Nome = "IMPRESSORA - SETOR A"; Modelo = "DCP-XXXX"; IP = "192.168.X.X1"; Tipo = "Brother" },
    [PSCustomObject]@{ Nome = "IMPRESSORA - SETOR B"; Modelo = "L3250";    IP = "192.168.X.X2"; Tipo = "Epson"   }
)
```

**3.** Execute o `Contador-Impressoras.bat` como Administrador

**4.** Para impressoras Epson: clique em **Usage Status** no navegador que abrir, depois digite o valor no terminal

**5.** Relatório salvo em `C:\TI\Relatorio_Impressoras.csv`

---

## Exemplo de Saída

| Nome | Modelo | IP | Serial | Status | PageCounter | DrumCount | Data |
|------|--------|----|--------|--------|-------------|-----------|------|
| IMPRESSORA - SETOR A | DCP-8157DN | 192.168.X.X1 | UXXXXXXXX | Online | 313729 | 5676 | 19/05/2026 14:30 |
| IMPRESSORA - SETOR B | L3250 | 192.168.X.X2 | XAXXXXX | Online | 1426 | - | 19/05/2026 14:31 |

<img width="1122" height="938" alt="image" src="https://github.com/user-attachments/assets/6e736ede-502b-496f-a51e-49806040933c" />
---

## Requisitos

- Windows 10 / 11 ou Windows Server 2016+
- PowerShell 5.1 ou superior (PowerShell 7+ recomendado)
- Acesso de rede às impressoras
- Impressoras com interface web habilitada (padrão na maioria dos modelos Brother/Epson)

---

## Licença

Este projeto está licenciado sob a **Licença MIT** — livre para usar, modificar e distribuir com atribuição de autoria.

---




> *"Automatizar o repetitivo para focar no que realmente importa."*
> — **Herminio Siqueira**

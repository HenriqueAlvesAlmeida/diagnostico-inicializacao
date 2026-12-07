<div align="center">

# 🔋 Diagnóstico de Inicialização

*Descobre por que o PC liga com a tela "Please enter setup to recover BIOS setting - Press F1" e diz como resolver.*

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/>
<img src="https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white" alt="plataforma"/>
<img src="https://img.shields.io/badge/vers%C3%A3o-1.0-2ea44f?style=flat-square" alt="versão"/>
<img src="https://img.shields.io/badge/status-Funcional-f59e0b?style=flat-square" alt="status"/>
<img src="https://img.shields.io/badge/c%C3%B3digo-fechado-6b7280?style=flat-square" alt="código"/>
<img src="https://img.shields.io/badge/feito%20com-IA%20%C2%B7%20Claude-D97757?style=flat-square&logo=claude&logoColor=white" alt="feito com"/>

[*⬇️ Baixar a versão mais recente*](https://github.com/HenriqueAlvesAlmeida/diagnostico-inicializacao/releases/latest)

</div>

<p align="center"><img src="docs/captura-demo.png" alt="Diagnóstico de Inicialização" width="820"/></p>

## 💡 Por que este projeto existe

A tela "Press F1 to Run SETUP" aparece sem explicação e a maioria das dicas na internet é tentativa e erro. Eu queria um programa que olhasse o histórico do próprio Windows e dissesse, com evidências, se é a bateria da placa-mãe, a BIOS ou outra coisa.

## 🎯 Objetivo

Diagnosticar, só lendo informações, se a placa-mãe está perdendo as configurações da BIOS e montar um passo a passo de correção.

## ✨ O que ele faz

- Conta quantas vezes a placa-mãe ligou com a data de fábrica (sinal de bateria CR2032 fraca)
- Modelo da placa-mãe, versão e idade da BIOS
- Compara o relógio do PC com a hora da internet
- Avisa se o DOCP/XMP da memória foi desligado depois que a BIOS zerou
- Desligamentos inesperados nos últimos 30 dias
- Modo de inicialização (UEFI/Legado e Secure Boot) e discos detectados
- Botão *Como corrigir*, laudo em HTML e verificação automática ao iniciar o Windows

## 🛠️ Feito com

<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#"/> <img src="https://img.shields.io/badge/.NET%20Framework%204.8-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET Framework 4.8"/> <img src="https://img.shields.io/badge/WMI-444?style=flat-square" alt="WMI"/> <img src="https://img.shields.io/badge/Event%20Log-444?style=flat-square" alt="Event Log"/>

## 🚀 Como usar

1. Baixe o `DiagnosticoInicializacao.exe` na aba *Releases* (não precisa instalar)
2. Dê dois cliques; se aparecer "O Windows protegeu o computador", clique em *Mais informações* → *Executar assim mesmo*
3. Veja o resultado de cada verificação e clique em *Como corrigir*
4. Opcional: marque *Verificar sozinho sempre que o Windows iniciar*

## ⌨️ Comandos

| Comando | O que faz |
|---|---|
| `DiagnosticoInicializacao.exe` | Abre o diagnóstico |
| `DiagnosticoInicializacao.exe /demo` | Modo demonstração com dados fictícios |

## 📋 Requisitos

- Windows 10 ou 11
- .NET Framework 4.8 (já vem no Windows)

## 🔒 Segurança e limites

- Somente leitura: não altera a BIOS nem o Windows
- A única coisa gravada é a opção de iniciar com o Windows, que você liga e desliga

## 🤖 Como foi feito

Este projeto foi criado com *Vibe Coding*: eu defini o problema, descrevi o comportamento esperado, testei e revisei cada versão, e o código foi escrito em parceria com o *Claude*, a IA da Anthropic. As decisões, os testes e a responsabilidade pelo projeto são minhas.

Achou um problema ou tem uma ideia? Abra uma [issue](https://github.com/HenriqueAlvesAlmeida/diagnostico-inicializacao/issues). 🙌

## 🗺️ Histórico e próximos passos

- [x] Versão 1.0 com 8 verificações
- [ ] Assinatura digital do executável

## 📄 Licença

Projeto de código fechado: este repositório mostra o que o programa faz e como usar, e o programa pronto fica na aba Releases. Veja [LICENSE](LICENSE).

---
<p align="center"><sub>Feito por <a href="https://github.com/HenriqueAlvesAlmeida">@HenriqueAlvesAlmeida</a> com Vibe Coding + Claude</sub></p>

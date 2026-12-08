# 🖥️ Suporte N1 — Script de automação com logs

![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-blue?logo=powershell)
![Windows](https://img.shields.io/badge/Windows-10%2B-0078D6?logo=windows)

Script em PowerShell que automatiza as tarefas mais comuns de **Suporte N1** no Windows (limpeza, diagnóstico de rede, verificação de integridade, backup e relatórios), através de um menu interativo. Cada ação é registrada em log com data e hora.

## Menu

```text
=========================================
   Suporte N1 Profissional - Menu Interativo
=========================================
1. Limpar arquivos temporários
2. Limpar cache do Power BI
3. Limpar navegadores (Chrome, Edge, Firefox)
4. Verificar integridade do Windows
5. Testar conexão de rede
6. Atualizar Windows
7. Reiniciar máquina
8. Relatório de hardware e software
9. Resetar rede
10. Backup rápido (zip) de Documentos e Desktop
11. Verificar serviços essenciais
12. Scan rápido Windows Defender
13. Inventário de processos pesados
14. Sair
=========================================
```

## Funcionalidades

- 🧹 Limpeza de arquivos temporários e do cache do Power BI
- 🌐 Limpeza de cache e histórico do Chrome, Edge e Firefox
- 🛠️ Verificação de integridade do Windows (`sfc /scannow`)
- 📡 Teste de conectividade e reset de rede (release/renew + flush DNS)
- 🔄 Atualização do Windows via módulo `PSWindowsUpdate`
- 💾 Backup compactado (zip) de Documentos e Desktop
- 🖥️ Relatório de hardware e software
- 🧩 Verificação de serviços essenciais (Windows Update, Spooler, Firewall)
- 🛡️ Scan rápido do Windows Defender
- 📈 Inventário dos processos que mais usam CPU
- 📝 Log único por sessão em `C:\SuporteN1_Logs`

## Pré-requisitos

- Windows 10 ou superior
- PowerShell 5.1+ ou PowerShell 7
- Permissão de administrador

## Como usar

```powershell
git clone https://github.com/Weverton-Correia/Suporte-N1.git
cd Suporte-N1

# Em um PowerShell aberto como Administrador:
Set-ExecutionPolicy -Scope Process Bypass
.\SuporteN1.ps1
```

## Estrutura de logs

```text
C:\SuporteN1_Logs\
├── Log_SuporteN1_20250914_103500.txt
├── Verificacao_Integridade_20250914_103600.txt
├── Teste_Rede_20250914_104200.txt
├── Relatorio_HW_SW_20250914_104800.txt
└── ...
```

## Autor

Weverton Arthur — [LinkedIn](https://www.linkedin.com/in/Weverton-Arthur/)

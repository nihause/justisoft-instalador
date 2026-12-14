# JustiSOFT

Sistema de gestão jurídica do escritório Rodrigo Niehues Chagas, versão em Python (PySide6), com banco Firebird.
Processos, agenda e prazos, peças, financeiro, funis de demandas e relatórios.

Este repositório publica os **instaladores** e é o canal de **atualização** do programa. O código-fonte é privado.

## Baixar

**[Última versão (Releases)](https://github.com/nihause/justisoft-instalador/releases/latest)**

| Sistema | Arquivo | Requisitos |
|---|---|---|
| Windows | [JustiSOFT-Instalador-0.9.1.exe](https://github.com/nihause/justisoft-instalador/releases/download/v0.9.1/JustiSOFT-Instalador-0.9.1.exe) | Windows 10 ou 11, 64 bits. Não pede senha de administrador |
| Linux | [justisoft_0.9.1_amd64.deb](https://github.com/nihause/justisoft-instalador/releases/download/v0.9.1/justisoft_0.9.1_amd64.deb) | Ubuntu 24.04 ou mais novo, 64 bits |

Também disponível no site da RODSOFT, na página de Downloads, com o mesmo arquivo e o mesmo SHA-256.

SHA-256 da versão 0.9.1:

```
effe2ba705c125e4ff47da945c302677a4eb9448abfa9a11c6d7b2ece1c845ca  JustiSOFT-Instalador-0.9.1.exe
c3cbf7a7eb442ec2b8984e0023ddf9d458b6db007d708a011147fa0e8e22af7c  justisoft_0.9.1_amd64.deb
```

Conferir no Windows (PowerShell):

```powershell
Get-FileHash .\JustiSOFT-Instalador-0.9.1.exe -Algorithm SHA256
```

Baixar sempre a versão mais nova pelo terminal (PowerShell com o GitHub CLI):

```powershell
gh release download --repo nihause/justisoft-instalador --pattern "*.exe"
```

## Instalar

**Windows**

1. Abra o instalador e siga avançar, avançar, concluir. Se o Windows avisar que o editor é desconhecido, clique em `Mais informações` e em `Executar assim mesmo`.
2. Abra o JustiSOFT. Em `Banco de dados Firebird`, informe o servidor, o caminho do banco no servidor, o usuário e a senha do banco, e a pasta dos arquivos. Clique em `Testar conexão`.
3. Deixe `Permitir gravar neste banco` desmarcado enquanto estiver apenas conferindo.
4. Para gerar documentos em Word e PDF, instale o LibreOffice.

**Linux**

```bash
sudo apt install ./justisoft_0.9.1_amd64.deb
```

Para reconhecer texto de imagens: `sudo apt install tesseract-ocr tesseract-ocr-por`.

A configuração fica na pasta do usuário e sobrevive às atualizações. Nenhum banco, senha ou documento vai dentro do instalador.

## Atualização

O programa instalado consulta as Releases deste repositório ao abrir e a cada 6 horas. Cada versão traz o instalador, o pacote do Linux, `manifest.json` e `manifest.sig`. O manifesto é assinado (Ed25519) e o programa só conhece a chave pública: sem assinatura válida nada é instalado. A atualização só acontece com a confirmação de quem está usando.
Para atualizar manualmente, basta baixar o instalador novo e executar por cima, sem desinstalar.

## Situação

Versão de testes para o piloto no escritório. O sistema em Delphi continua em produção e não é alterado por este projeto.

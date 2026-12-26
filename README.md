# JustiSoft Desktop

Sistema de gestão jurídica do escritório Rodrigo Niehues Chagas, versão em Python (PySide6), com banco Firebird.
Processos, agenda e prazos, financeiro, funis de demandas e relatórios.

Este repositório publica os **instaladores** e é o canal de **atualização** do programa. O código-fonte é privado.

## Baixar

**[Última versão (Releases)](https://github.com/nihause/justisoft-instalador/releases/latest)**

| Sistema | Arquivo | Requisitos |
|---|---|---|
| Windows | [JustiSoft-Desktop-Instalador-0.9.6.exe](https://github.com/nihause/justisoft-instalador/releases/download/v0.9.6/JustiSoft-Desktop-Instalador-0.9.6.exe) | Windows 10 ou 11, 64 bits. Não pede senha de administrador |
| Linux | [justisoft_0.9.6_amd64.deb](https://github.com/nihause/justisoft-instalador/releases/download/v0.9.6/justisoft_0.9.6_amd64.deb) | Ubuntu 24.04 ou mais novo, 64 bits |

Também disponível no site da RODSOFT, na página de Downloads, com o mesmo arquivo e o mesmo SHA-256.

SHA-256 da versão 0.9.6:

```
d74e7c23c7afae30911726da45ca575313810ca2686ae4e75ab8b53c0d9f7ad4  JustiSoft-Desktop-Instalador-0.9.6.exe
9c21649bdac0a45aaba3271726cc637967193ef73a9057a1c676b9c5f3445081  justisoft_0.9.6_amd64.deb
```

Conferir no Windows (PowerShell):

```powershell
Get-FileHash .\JustiSoft-Desktop-Instalador-0.9.6.exe -Algorithm SHA256
```

Baixar sempre a versão mais nova pelo terminal (PowerShell com o GitHub CLI):

```powershell
gh release download --repo nihause/justisoft-instalador --pattern "*.exe"
```

## Instalar

**Windows**

1. Abra o instalador e siga avançar, avançar, concluir. Se o Windows avisar que o editor é desconhecido, clique em `Mais informações` e em `Executar assim mesmo`.
2. Abra o JustiSoft Desktop e clique em `Configurar`. Informe o caminho do banco (por exemplo `SERVIDOR/3050:C:\Dados\BANCO.FDB`), o usuário e a senha do banco, e a pasta dos arquivos. Clique em `Testar conexão` e depois em `Conectar e salvar`.
3. Deixe `Permitir gravar neste banco` desmarcado enquanto estiver apenas conferindo.
4. Para gerar documentos em Word e PDF, instale o LibreOffice.

**Linux**

```bash
sudo apt install ./justisoft_0.9.6_amd64.deb
```

Para reconhecer texto de imagens: `sudo apt install tesseract-ocr tesseract-ocr-por`.

A configuração fica na pasta do usuário e sobrevive às atualizações. Nenhum banco, senha ou documento vai dentro do instalador.

## Atualização

O programa instalado consulta as Releases deste repositório ao abrir e a cada 6 horas. Cada versão traz o instalador, o pacote do Linux, `manifest.json` e `manifest.sig`. O manifesto é assinado (Ed25519) e o programa só conhece a chave pública: sem assinatura válida nada é instalado. A atualização só acontece com a confirmação de quem está usando.
Para atualizar manualmente, basta baixar o instalador novo e executar por cima, sem desinstalar.

## Situação

Versão de testes para o piloto no escritório. O sistema em Delphi continua em produção e não é alterado por este projeto.

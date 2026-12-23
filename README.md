# Panda Photo — atualizações oficiais

Este repositório distribui as atualizações do Panda Photo para Windows e macOS.

## Como funciona

- O aplicativo consulta `latest.json` ao abrir, se houver conexão com a internet.
- Se houver uma versão superior à instalada, mostra um aviso com as novidades.
- O cliente escolhe **Baixar e atualizar** ou **Lembrar depois**.
- O pacote é validado por SHA-256 antes de ser iniciado.
- Os instaladores oficiais preservam licença, presets, configurações e dados do cliente.

## Publicar a versão inicial 4.45.1

1. Envie `latest.json`, `README.md` e `SHA256SUMS.txt` para a raiz do branch `main`.
2. Crie uma Release com a tag `v4.45.1` e o título `Panda Photo 4.45.1`.
3. Anexe os dois instaladores com estes nomes exatos:
   - `PandaPhoto-4.45.1-Windows.bat`
   - `PandaPhoto-4.45.1-Mac.command`
4. Publique a Release como estável (não marque como pré-lançamento).

Os checksums SHA-256 já estão em `latest.json`. Não renomeie os instaladores.

## Publicar versões futuras

1. Gere os instaladores Windows e Mac do mesmo código-fonte e defina a mesma versão em `revela/app.py` e nos metadados dos instaladores.
2. Calcule o SHA-256 dos arquivos finais.
3. Crie uma Release `vX.Y.Z` e envie os dois instaladores.
4. Atualize `latest.json` no branch `main` com versão, notas, nomes, URLs e SHA-256 dos novos instaladores.
5. Confirme que o manifesto está em `https://raw.githubusercontent.com/Adalbertoajr/PandaPhoto-Updates/main/latest.json`.

**Importante:** a versão 4.45.1 instala o mecanismo pela primeira vez. Clientes que ainda usam 4.45.0 precisam receber e executar o instalador 4.45.1 uma vez. Depois disso, as atualizações podem ser oferecidas dentro do Panda Photo.

## Segurança e privacidade

O atualizador usa HTTPS, limita os endereços de download a Releases deste repositório e verifica o SHA-256 do instalador antes de executá-lo. A verificação não envia fotos, presets, chaves de ativação nem dados pessoais ao GitHub. O manifesto contém somente versão, notas e metadados públicos dos instaladores.

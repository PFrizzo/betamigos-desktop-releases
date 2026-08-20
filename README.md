# BetAmigos Desktop — releases

Binários do cliente desktop **BetAmigos Terminal**. Este repositório contém **apenas artefatos**; o
código-fonte é privado.

Cada release traz dois arquivos:

| arquivo | o que é |
|---|---|
| `BetAmigos-<versão>.zip` | a aplicação (one-folder) |
| `manifest.json` | o mesmo pacote descrito e **assinado** (Ed25519) |

## Por que é público

O cliente se atualiza sozinho baixando daqui. Asset de repositório privado exige token para baixar,
e um token embutido no binário estaria vazado no primeiro usuário — então o repositório é público e
a proteção vem da **assinatura**, não do sigilo.

O app verifica o `manifest.json` com uma chave pública embutida nele e recusa qualquer pacote que
não bata. Publicar aqui não permite a ninguém distribuir uma atualização: sem a chave privada, o
cliente rejeita.

## Instalação

Por usuário, em `%LOCALAPPDATA%\Programs\BetAmigos` — nunca em `Program Files`, onde a troca de
pasta da atualização exigiria elevação a cada versão.

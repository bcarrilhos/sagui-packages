# Pacotes do Sagui OS

Programas e bibliotecas prontos para o Sagui OS, instalados pelo `apt` do sistema:

```sh
sudo apt update
apt search imagem
sudo apt install python3 git
```

Os arquivos ficam em [`x86_64-unknown-redox/`](x86_64-unknown-redox). Não é preciso
baixar nada à mão: o `apt` encontra o pacote, as dependências e confere a assinatura.

## Assinatura

O arquivo [`indice.toml`](x86_64-unknown-redox/indice.toml) tem o hash de tudo o que está aqui e é assinado
com a chave pública de [`id_ed25519.pub.toml`](id_ed25519.pub.toml), que já vem gravada no sistema. O `apt`
recusa o que não estiver nele, um índice antigo e um vencido.

## Origem e licenças

- A maior parte foi compilada pelo projeto [Redox OS](https://www.redox-os.org) e é redistribuída sem
  mudar o conteúdo. O código e as receitas estão em
  [gitlab.redox-os.org/redox-os/redox](https://gitlab.redox-os.org/redox-os/redox), em `recipes/`.
- Os demais foram compilados para o Sagui OS a partir do código publicado pelos autores. `apt show NOME`
  mostra a versão usada.
- Cada programa mantém a licença do próprio autor.

O Sagui OS é um projeto independente. Não é feito, aprovado nem apoiado pelo projeto Redox nem pelos
autores dos programas.

# vicerpf-buzzacaro

Fork do [vicerpf](https://github.com/0x000NULL/vicerpf), de Ethan Aldrich (licença MIT). O vicerpf lista, extrai, converte e reconstrói os arquivos RPF9 do GTA VI (Xbox 1.0.2.1).

Este fork acrescenta o que faltava para pôr **conteúdo novo** no jogo sem substituir nada que já existe:

## O que há de novo

### 1. Entradas novas de qualquer tipo num `.rpf`, inclusive recursos (`.zft`, `.zdd`, `.zdr`, `.zmt`)
O vicerpf original recusa com "adding a resource is not supported". Agora, um arquivo com nome novo numa pasta de mod vira uma entrada nova. A localização dela (os sinais do tipo de recurso) é copiada de uma entrada existente do mesmo tipo:
- **mesmo tamanho:** a entrada-modelo é uma do mesmo tipo e com o mesmo tamanho total (o caso de um clone, como `buzz_sherman_hi.zft` feito a partir de `rhino_hi.zft`);
- **tamanho diferente:** ponha ao lado um arquivo `<entrada>.virtual` com o tamanho do bloco virtual em decimal.

Funciona no `mod check`, no `mod pack`, no `mod install` e no `add`.

### 2. Texturas novas num store `.ttpf`
O original só trocava texturas existentes ("has no texture"). Agora:
- `<store>.ttpf/<nome>.png` acrescenta a textura `name64(<nome>)` (ou o hash de 16 dígitos hex, se o nome for o próprio hash). O tamanho, o formato e os níveis são copiados de uma textura do mesmo tamanho (prefere BC7 sRGB).
- `<store>.ttpf/<nome>@<modelo>.png` escolhe a textura-modelo.

O índice ganha o descritor e o hash em ordem; os blocos antigos andam páginas inteiras de 4 KiB e os novos vão para o fim do arquivo. Nos stores particionados (`ttdb_peds_0_3`...), o hash precisa cair na partição (`hash & n == i`), e o erro diz em qual store a textura vai.

## Provas (offline)
- `add` de `buzz_sherman_hi.zft` em `vehicles_military.rpf`: a entrada nova volta idêntica ao arquivo dado, e o `verify --data` passou nas 526.539 entradas do `levels.rpf` com 0 problemas.
- 2 texturas novas no `ttdb_vehicles.ttpf`: o `verify` do store deu 0 problemas, as novas decodificam com os pixels dados e as antigas conferidas ficaram iguais.

Nada disso foi testado dentro do jogo por este fork.

## Compilar
```
cargo build --release
```
O binário sai em `target/release/vicerpf.exe`. O resto da documentação (comandos, formatos) está em [README.original.md](README.original.md) e em `docs/`.

## Créditos
- **vicerpf**: Ethan Aldrich ([0x000NULL/vicerpf](https://github.com/0x000NULL/vicerpf)), licença MIT. O `LICENSE` original foi mantido.
- **Extensões deste fork** (entradas novas e texturas novas): Buzzacaro ([Buzzacar0](https://github.com/Buzzacar0)), com o Claude (Anthropic).

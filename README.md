# sng2zip · Pixel Riff

Converta vários arquivos **.sng** (do [Chorus Encore](https://chorus.fightthe.pw/)) para
**.zip no formato Clone Hero**, prontos para importar no **Pixel Riff** — direto no
navegador, sem enviar arquivo nenhum para servidor.

**Usar agora:** https://fabinhooh.github.io/sng2zip-pixel-riff/

## Como funciona

1. Baixe os arquivos `.sng` das músicas que você quer no Chorus Encore.
2. Arraste ou selecione vários `.sng` de uma vez na página.
3. Cada música vira um `.zip` com uma pasta `Artista - Título` contendo `song.ini`
   (montado dos metadados do `.sng` quando ele não traz um), `notes.chart`/`notes.mid`,
   o áudio e a capa.
4. Baixe **um zip só de lote** — dentro dele vão os vários `.zip` individuais, um por
   música. Extraia e importe cada um no Pixel Riff. Também dá para baixar cada música
   separada.

## Detalhes

- **100% no seu aparelho:** a conversão roda no navegador (JavaScript puro, sem
  bibliotecas externas e sem CDN). Nenhum arquivo sai do seu dispositivo.
- **Vídeo removido por padrão** para o zip ficar leve (dá para desligar na página).
- **Nomes duplicados** ganham `(2)`, `(3)`… automaticamente.
- **Erro por arquivo** (ex.: arquivo inválido ou truncado) não derruba o lote.
- Avisos quando falta `notes.chart`/`notes.mid` ou áudio reconhecido.
- Os zips são gerados sem recompressão (STORE): o áudio `.opus` e a capa `.jpg` já são
  comprimidos, então o tamanho fica praticamente igual e a conversão é rápida.

## Rodar localmente

É um único `index.html` sem dependências: baixe o arquivo e abra no navegador, ou sirva
a pasta com qualquer servidor estático.

## Licença

[MIT](LICENSE)

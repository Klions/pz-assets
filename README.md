# pz-assets

Imagens públicas das páginas da Steam Workshop dos mods de Project Zomboid do Klions. O código de cada mod fica no repositório dele (privado); aqui ficam só as imagens, para a descrição da Steam conseguir mostrá-las.

As imagens são servidas pelo [jsDelivr](https://www.jsdelivr.com/), uma CDN gratuita com servidores no mundo todo e sem limite de banda. Cada link fica assim:

```
https://cdn.jsdelivr.net/gh/Klions/pz-assets@main/<ModId>/<língua>/<arquivo>
```

Exemplo: https://cdn.jsdelivr.net/gh/Klions/pz-assets@main/SmartAnimalWaste/en/cover.gif

## Organização

```
<ModId>/            uma pasta por mod, com o mesmo nome do id do mod.info
  en/               imagens da descrição em inglês
  preview.gif       miniatura animada da Oficina (512x512, até 1 MB)
SmartFarm/          o que é comum à coleção Smart Farm (mods de fazenda automática)
  en/cycle.gif          a volta entre os três mods
  kofi.png              botão do Ko-fi
  SmartFarm-White.png   logo para fundo escuro
  SmartFarm-Black.png   logo para fundo claro
```

## Regras

- Só imagens (PNG, GIF, JPG). Nada de código, arquivos de trabalho (.psd, .kra) ou vídeos.
- As imagens são geradas e enviadas pela ferramenta do repositório de cada mod. Nos mods da coleção Smart Farm: `python tools/steam_scenes.py` grava as cenas e `python tools/publish_steam_images.py` copia para cá, faz commit e push, confere cada link e limpa o cache do jsDelivr do que mudou.
- Mesmo nome com imagem nova exige limpar o cache do jsDelivr: `https://purge.jsdelivr.net/gh/Klions/pz-assets@main/<caminho>` (a ferramenta faz isso sozinha).
- A descrição da Steam tem limite de 8.000 caracteres, e cada link conta: nomes de pasta e de arquivo curtos.
- Só apague uma imagem depois que nenhuma página no ar usar mais o link dela (`publish_steam_images.py --limpar` confere isso na Steam).
- O repositório não pode passar de 50 MB, que é o que o jsDelivr serve.

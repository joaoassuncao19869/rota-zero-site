# Texturas da Terra: origem, licença e crédito

**Crédito obrigatório de exibição (usar em "Sobre", créditos da loja e material de divulgação):**
"Imagens da Terra: NASA Visible Earth / Earth Observatory (Blue Marble, Black Marble)."
Em inglês: "Earth imagery: NASA Visible Earth / NASA Earth Observatory (Blue Marble, Black Marble)."

## Licença
Imagens produzidas pela NASA são de **domínio público** nos EUA (NASA Media Usage Guidelines: material da NASA
não tem direitos autorais, pode ser usado comercialmente, pede-se o crédito à NASA e **não se pode sugerir apoio
ou endosso da NASA** nem usar o logotipo da NASA). O app e o site não usam o logotipo da NASA nem dizem que a NASA apoia o produto.
https://www.nasa.gov/nasa-brand-center/images-and-media/

## De onde vieram os arquivos (07/12/2026)
Os servidores da NASA (visibleearth.nasa.gov, eoimages.gsfc.nasa.gov, svs.gsfc.nasa.gov) estavam bloqueados (HTTP 403)
nesta máquina, assim como unpkg e jsDelivr. As imagens foram baixadas do **registro npm**, de pacotes que redistribuem
as texturas da NASA (o código desses pacotes é MIT; as imagens continuam sendo da NASA, domínio público):

| Arquivo aqui | Produto NASA | Veio de (npm) | Arquivo original | Tratamento |
|---|---|---|---|---|
| `day-4k.jpg` (4096x2048), `day-2k.jpg` (2048x1024) | **Blue Marble: Next Generation** com topografia e batimetria (NASA Earth Observatory / Visible Earth, Reto Stöckli et al.) | `three-globe@2.45.7` (https://registry.npmjs.org/three-globe/-/three-globe-2.45.7.tgz) | `example/img/earth-blue-marble.jpg` (4096x2048) | JPEG q90 (4K) e redução Lanczos q88 (2K) |
| `night-4k.jpg` (4096x2048), `night-2k.jpg` | **Black Marble 2012 / Earth at Night** (NASA Earth Observatory, dados VIIRS Day/Night Band do Suomi NPP; terra ao luar e luzes das cidades) | `three-globe@2.45.7` | `example/img/earth-night.jpg` (4096x2048) | JPEG q88; o shader separa as luzes (laranja) da terra ao luar |
| `clouds-2k.jpg` (2048x1024, cinza) | **Blue Marble: Clouds** (NASA Visible Earth, composição de nuvens MODIS) | `earth-visualization@1.1.0` (https://registry.npmjs.org/earth-visualization/-/earth-visualization-1.1.0.tgz; o README do pacote declara "bundled NASA imagery (public domain)") | `dist/textures/earth_clouds_4096x2048.jpg` | redução para 2048x1024, q85 |
| `normal-spec-2k.jpg` (2048x1024) | R,G = mapa de normais calculado da **Topography** (NASA Visible Earth, SRTM/GTOPO30); B = **máscara de oceano** (especular, derivada da Blue Marble land/water mask) | `earth-visualization@1.1.0` | `dist/textures/topography_2048x1024.png` e `dist/textures/specular_map_2048x1024.jpg` | normais por diferenças centrais (desfoque 1,2 px, ganho 9) + máscara no canal azul, q92 |
| `globe-still.webp`, `globe-still-day.webp`, `globe-still-small.webp` | renderização do próprio globo com as texturas acima | gerado por `scripts/render-globe.cjs` | | reserva estática (Reduzir movimento, sem WebGL) |

Conferência visual: os arquivos batem com os produtos da NASA (Blue Marble NG dezembro com batimetria; Black Marble 2012 com
a terra azulada ao luar e as luzes alaranjadas; nuvens Blue Marble com o pólo sul coberto). Quando houver acesso aos
servidores da NASA, dá para trocar pelos originais em resolução maior sem mudar código (mesmos nomes de arquivo):
- Blue Marble NG (dez., topo + batimetria): https://visibleearth.nasa.gov/images/74142 (`world.topo.bathy.200412.3x5400x2700.jpg`)
- Black Marble 2012: https://earthobservatory.nasa.gov/features/NightLights (`dnb_land_ocean_ice.2012.3600x1800.jpg`)
- Nuvens: https://visibleearth.nasa.gov/images/57747 (`cloud_combined_2048.jpg`)
- Topografia: https://visibleearth.nasa.gov/images/73934

Nenhuma textura de fonte com licença restrita foi usada (as texturas "Planet Pixel Emporium" e as de "Solar System Scope",
comuns em exemplos de globo, ficaram de fora). O `clouds.png` do pacote `globe.gl` também ficou de fora porque não
declara a origem.

## Código
three.js r187 (`three@0.187.0`, MIT, (c) 2010-2026 three.js authors), embutido em `globe3d.js`.

# Mapa dos contentores

Aplicação web com a localização dos contentores de lixo indiferenciado da União das Freguesias de Carreira e Fonte Coberta (Barcelos), sobre o OpenStreetMap.

**Abrir:** https://antunesjusto.github.io/mapa-contentores/

## O que faz

- Mostra cada local com o número de contentores, foto e coordenadas.
- Mostra a tua posição por GPS e abre as direções até ao contentor no Apple Maps ou no Google Maps.
- Permite adicionar, editar, mover e apagar locais.
- Procura ruas e mostra as que ainda não têm fotos.
- Exporta a lista.
- Em `percursos.html`, mostra 4 etapas (40 km) para fotografar com o Mapillary as ruas em falta, com links para o Apple Maps (iOS 18.4 ou mais recente).

## Guardar alterações para todos

O que marcares fica guardado só no browser do teu aparelho. Para publicar:

1. Na aplicação, carrega em **Descarregar lista (JSON)**.
2. No GitHub, abre a pasta `dados` e escolhe **Add file > Upload files**.
3. Envia o ficheiro com o nome `contentores.json`, para substituir o que lá está.

## Correr no computador

```bash
python3 -m http.server 8000
```

Depois abre http://localhost:8000.

## Estado dos dados

Os 4 locais iniciais vêm de fotos de 8 de setembro de 2024, que cobrem cerca de 6% das estradas da freguesia. A lista não está completa e deve ser confirmada no terreno.

## Fontes e licenças

- Mapa, ruas (`dados/ruas.json`) e percursos (`dados/percursos.json`): © colaboradores do OpenStreetMap, [ODbL](https://www.openstreetmap.org/copyright). Nome corrigido por conhecimento local: Rua Dom António Barroso (no OpenStreetMap, parte está como Rua da Giesta e parte sem nome).
- Fotos (`fotos/`): Mapillary, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), recortadas e a primeira aclarada. Originais: [1](https://www.mapillary.com/app/?pKey=1573711006858468&focus=photo), [2](https://www.mapillary.com/app/?pKey=804994581707905&focus=photo), [3](https://www.mapillary.com/app/?pKey=1272819183707149&focus=photo), [4](https://www.mapillary.com/app/?pKey=1285061805812037&focus=photo).
- [Leaflet](https://leafletjs.com) 1.9.4 (`lib/`): BSD-2-Clause.

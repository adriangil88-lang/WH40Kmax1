# Mapas de URLs regenerados

- `forceorg_units_deep.json`: ensamblajes de unidades del mod ForceOrg (3753014527), salida de `tools/units_deep.py` de Wh40K.
- `forceorg_texturas_tamanos.json`: texturas de unidad [url, bytes, tipo MIME] (primer reparto).
- `forceorg_extras_tamanos.json`: extras de ForceOrg (mallas, assetbundles, cartas...): `cat` url→tipo y `res` [url, bytes, url_que_funcionó, error].
- `mods_terreno_mapas.json`: URLs de los mods LCT (3710681747), Crusade Map Imperial Factory (3721517817), Crusade Map Hive city walls (3735650908) y Warhammer 40k Map Layouts (3758156363) que no estaban ya subidas: tipo, mods de origen, tamaño y URL que respondió.
  `bytes` null = no accesible (404 o host bloqueado); 0 o negativo = respondió sin Content-Length.
- `mods_candidatos_40k_mapas.json`: 11 mods de 40k con modelos o mesas encontrados en Workshop (IDs en `mods`): All Astra Militarum Models, Tyranids Attack, Craftworld Eldar Models, Exodites, 40k Combat Patrol 10th (Scripted), World Eaters Models, Death Guard HD scans, Shadowspear, Horde Mode, 40k Combat Patrol, 40k 10e Table. Son CANDIDATOS: no consta que sean los mods usados por la app para «61 unidades de otros mods». Solo URLs nuevas (no subidas antes). `bytes` null = no accesible (404 o host bloqueado).

## Warhammer 40k 11th - Every Detachment and Stratagem (3782281802, AquelePedro)
Mapa en `mod_3782281802_every_detachment_stratagem_mapa.json`: 1.487 URLs únicas (1.483 FaceURL + DiffuseURL…), 3 ya estaban subidas y las 1.484 restantes dan **404** en el CDN de Steam, así que no hay nada que descargar de este mod.

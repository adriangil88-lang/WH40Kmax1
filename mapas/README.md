# Mapas de URLs regenerados

- `forceorg_units_deep.json`: ensamblajes de unidades del mod ForceOrg (3753014527), salida de `tools/units_deep.py` de Wh40K.
- `forceorg_texturas_tamanos.json`: texturas de unidad [url, bytes, tipo MIME] (primer reparto).
- `forceorg_extras_tamanos.json`: extras de ForceOrg (mallas, assetbundles, cartas...): `cat` url→tipo y `res` [url, bytes, url_que_funcionó, error].
- `mods_terreno_mapas.json`: URLs de los mods LCT (3710681747), Crusade Map Imperial Factory (3721517817), Crusade Map Hive city walls (3735650908) y Warhammer 40k Map Layouts (3758156363) que no estaban ya subidas: tipo, mods de origen, tamaño y URL que respondió.
  `bytes` null = no accesible (404 o host bloqueado); 0 o negativo = respondió sin Content-Length.

## Problemas con la instalación

* Para cambiar el sentido de las coordenadas(lat, lon) al recuperar los datos geom de la base de datos:
** Ejecutar en la base de datos la sentencia:
`ALTER TABLE sometable 
  ALTER COLUMN geom TYPE geometry(LineString,4326) 
  USING 
    ST_FlipCoordinates(
        geom)::geometry(LineString,4326);`

* Si no nos permite esto por error del srsid:
** ERROR:  Geometry SRID (0) does not match column SRID (4326)
** Cambio del SRS de una tabla
Tras la importación de una capa mediante shp2pgsql nos damos cuenta de que en el momento de la carga no se eligió el SRS de la misma por lo que ahora nos aparece con el SRS por defecto 0 (versiones de PostGIS >= 2.0). Para no realizar la importación de nuevo vamos a ver como se puede cambiar el SRS de la capa.
Actualizar el srid

SELECT UpdateGeometrySRID('nombre_tabla','nombre_colum_geom',4326);
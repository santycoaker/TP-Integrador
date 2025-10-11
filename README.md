# Trabajo Integrador - Programación II
Integrantes: 

Informe del Alcance del Programa
1. Título del Proyecto
Sistema de Gestión Deportiva 
2. Descripción General
El sistema tiene como objetivo gestionar la información de clubes deportivos, jugadores y los goles realizados en partidos oficiales.
 Permite registrar, consultar y analizar datos relacionados con los jugadores, clubes y estadísticas de goles, de forma ordenada y modular.

3. Objetivos del Sistema
 Objetivo General:
Desarrollar una aplicación que permita administrar y analizar la información del ámbito deportivo, facilitando la carga y visualización de datos de clubes, jugadores y goles.
Objetivos Específicos:
Registrar clubes, jugadores y goles con sus respectivos datos.


Consultar listados completos de cada entidad.


Buscar jugadores por DNI y clubes por ID.


Generar un ranking de goleadores ordenado según la cantidad de goles convertidos.


Mantener una estructura clara y separada entre gestión de datos (Manager) y operaciones (Funciones).



4. Alcance
El programa está orientado a ligas deportivas o asociaciones que desean mantener un registro organizado de la actividad de los jugadores y los clubes.
 Incluye:
Módulo de jugadores: datos personales, club, rendimiento y estado físico.


Módulo de clubes: información institucional, presidente, torneos ganados, partidos jugados, goles totales.


Módulo de goles: detalle de cada gol realizado (tipo, partido, minuto, jugador).


No incluye, en esta versión:
Persistencia en archivos binarios (aunque se puede agregar a futuro).


Interfaz gráfica (funciona por consola).


Validaciones de integridad entre entidades (por ejemplo, verificar que el DNI del jugador exista antes de registrar un gol).



5. Estructura del Sistema
El sistema se organiza en módulos y clases independientes:
Clases base de datos: Jugador, Club, Gol, Fecha


Gestor principal: Manager


Módulo de operaciones: Funciones


Cada módulo se define en archivos separados (.h y .cpp) para mantener una estructura ordenada y escalable.

[Ver diagrama de clases](./diagrama.md)

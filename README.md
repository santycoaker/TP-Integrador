Sistema de Gestión Deportiva

Trabajo Integrador – Programación II
Autor: Alejo Tomizzi
Dago Prato

📝 Descripción General

El Sistema de Gestión Deportiva permite administrar información relacionada con clubes, jugadores y goles realizados en partidos oficiales.
El programa funciona mediante consola y está desarrollado en C++, utilizando archivos binarios para la persistencia de datos.

Su arquitectura es modular, con clases independientes, managers específicos, archivos dedicados a la persistencia y submenús para cada entidad.

🎯 Objetivos del Sistema

General: Crear una aplicación capaz de gestionar y analizar datos deportivos de forma eficiente, ordenada y escalable.

Específicos: 

- Registrar clubes, jugadores y goles con todos sus datos correspondientes.
- Consultar listados completos por entidad.
- Buscar jugadores por DNI y clubes por ID.
- Generar un ranking de goleadores.

Mantener una separación clara entre:

- Gestión de datos → Managers
- Persistencia → Archivos binarios
- Operaciones del usuario → Submenús

📌 Alcance

El sistema está orientado a ligas deportivas, asociaciones o clubes que requieren un registro ordenado de su actividad.
Incluye:

Módulo Jugadores: Datos personales, club asociado, estado físico, rendimiento y goles.

Módulo Clubes: Datos institucionales, presidente, torneos, partidos jugados, goles totales.

Módulo Goles: Tipo de gol, minuto, partido, fecha, jugador autor.

Estructura del Sistema
Cada entidad principal posee cuatro componentes:

✔ 1. Clase (Modelo de datos)

- Define atributos y métodos de acceso (getters y setters).
- Clases: Jugador, Club, Gol, Fecha.

✔ 2. Manager (Lógica y validaciones)

Gestiona la creación, modificación, validación y cálculo de estadísticas.
Managers:

- JugadorManager
- ClubManager
- GolManager

✔ 3. Archivo (Persistencia)

Lee, guarda, modifica y busca información en archivos binarios.
Archivos:

- ArchivoJugador
- ArchivoClub
- ArchivoGol

✔ 4. Submenú (Interacción con el usuario)

Cada módulo tiene su propio submenú encargado de las operaciones:
- Menú Jugadores
- Menú Clubes
- Menú Goles

💾 Persistencia de Datos

Los datos se almacenan en archivos binarios dentro del directorio datos
- datos/jugadores.dat
- datos/clubes.dat
- datos/goles.dat
Esto permite conservar la información entre ejecuciones del programa.

🔧 Tecnologías Utilizadas

Lenguaje: C++
- Persistencia: Archivos binarios (fstream)
- Arquitectura: Modular (archivos .h y .cpp)
- Interacción: Consola

📚 Funcionalidades Principales

👥 Jugadores
- Alta / baja / modificación
- Búsqueda por DNI
- Listado completo

🏟️ Clubes
- Registro y consulta
- Estadísticas del club
- Listado completo

⚽ Goles

- Registro de goles
- Relación jugador → gol
- Actualización automática de estadísticas
- Ranking
- Ranking de goleadores ordenado por cantidad de goles

📊 Diagrama General del Sistema
<img width="842" height="1032" alt="Fulbo drawio" src="https://github.com/user-attachments/assets/a7d9dfc5-8b26-427d-ac40-412377d570ea" />



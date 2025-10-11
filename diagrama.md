# Diagrama de Clases

A continuación se detalla el diagrama de clases del sistema de gestión de clubes deportivos, jugadores y goles.

```text

┌──────────────────────────┐
│        Club              │
├──────────────────────────┤
│ - idClub: int            │
│ - nombre: char[40]       │
│ - presidente: char[40]   │
│ - fechaInscripcion: Fecha│
│ - torneosGanados: int    │
│ - eliminado: bool        │
├──────────────────────────┤
│ + getIdClub(): int       │
│ + getNombre(): string    │
│ + ...                    │
└──────────────────────────┘
            ▲
            │1
            │
            │*
┌──────────────────────────┐
│       Jugador            │
├──────────────────────────┤
│ - dni: int               │
│ - idClub: int            │
│ - nombre: char[30]       │
│ - apellido: char[30]     │
│ - telefono: char[15]     │
│ - email: char[40]        │
│ - fechaNacimiento: Fecha │
│ - eliminado: bool        │
├──────────────────────────┤
│ + getDni(): int          │
│ + getIdClub(): int       │
│ + ...                    │
└──────────────────────────┘
            ▲
            │1
            │
            │*
┌────────────────────────┐
│         Gol            │
├────────────────────────┤
│ - idGol: int           │
│ - nroPartido: int      │
│ - dniJugador: int      │
│ - tipoGol: int         │
│ - eliminado: bool      │
├────────────────────────┤
│ + getIdGol(): int      │
│ + getTipoGol(): int    │
│ + ...                  │
└────────────────────────┘

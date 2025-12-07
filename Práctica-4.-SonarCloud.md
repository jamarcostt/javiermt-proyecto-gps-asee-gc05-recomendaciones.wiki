# Informe de Refactorización y Calidad de Código

## Microservicio de Recomendaciones

## 1. Introducción

El objetivo de esta intervención en el código fuente ha sido alinear el
estilo de programación con los estándares de Python (PEP 8) y eliminar
redundancias sintácticas que afectaban la legibilidad y limpieza del
código.

Se abordaron dos áreas principales:

-   Normalización de nomenclatura
-   Limpieza de cadenas de texto

## 2. Normalización de Nomenclatura (Snake Case)

<img width="1059" height="708" alt="Captura de pantalla 2025-12-07 193546" src="https://github.com/user-attachments/assets/0ffb04cb-b11c-4065-866e-018420a066f9" />

En Python la convención recomendada para nombres de variables y
argumentos es snake_case.\
Se detectó una mezcla inconsistente con el estilo camelCase (típico de lenguajes como Java o JavaScript). Esta inconsistencia dificulta la lectura y el uso de herramientas de autocompletado. A continuación se detallan las correcciones realizadas en las entidades principales del dominio (Usuario, Artista y Canción).

### A. Corrección de idUser a id_user
El uso de idUser rompía la coherencia con el resto de las consultas SQL que utilizan user_id.

#### Caso 1: get_user_plays
Se unificó el argumento para coincidir visualmente con el campo de la base de datos.

**Antes:**
``` python
def get_user_plays(idUser): 
    cur.execute(
        "SELECT track_id, timestamp FROM plays WHERE user_id = %s ORDER BY timestamp DESC",
        (idUser,)
    )
```

**Después:**
``` python
def get_user_plays(id_user): 
    cur.execute(
        "SELECT track_id, timestamp FROM plays WHERE user_id = %s ORDER BY timestamp DESC",
        (id_user,)
    )
```

#### Caso 2: get_user_likes

**Antes:**
``` python
def get_user_likes(idUser): 
    cur.execute("SELECT track_id, timestamp FROM likes WHERE user_id = %s", (idUser,))
```

**Después:**
``` python
def get_user_likes(id_user): 
    cur.execute("SELECT track_id, timestamp FROM likes WHERE user_id = %s", (id_user,))
```

### B. Corrección de idArtist a id_artist
La variable idArtist se utilizaba tanto para llamadas a API externas como para lógica interna. 
El cambio a id_artist estandariza el manejo de identificadores externos.

#### Caso 3: get_artist_plays

**Antes:**
``` python
def get_artist_plays(idArtist):
    tracks_data = _fetch_from_content(f"/artists/{idArtist}/tracks")
    if not track_ids:
        return [{"artist_id": idArtist, "total_plays": 0}]
```

**Después:**
``` python
def get_artist_plays(id_artist):
    tracks_data = _fetch_from_content(f"/artists/{id_artist}/tracks")
    if not track_ids:
        return [{"artist_id": id_artist, "total_plays": 0}]
```

### C. Corrección de idTrack a id_track
Se aplicó la misma lógica para get_track_plays y get_track_likes, asegurando que todas las funciones de acceso a datos (User, Artist, Track) sigan el mismo patrón de firma.

#### Caso 4: get_track_plays

**Antes:**
``` python
def get_track_plays(idTrack):
    cur.execute("SELECT COUNT(*) FROM plays WHERE track_id = %s", (idTrack,))
```

**Después:**
``` python
def get_track_plays(id_track):
    cur.execute("SELECT COUNT(*) FROM plays WHERE track_id = %s", (id_track,))
```

#### Caso 5: get_track_likes

**Antes:**
``` python
def get_track_likes(idTrack):
    cur.execute("SELECT COUNT(*) FROM likes WHERE track_id = %s", (idTrack,))
```

**Después:**
``` python
def get_track_likes(id_track):
    cur.execute("SELECT COUNT(*) FROM likes WHERE track_id = %s", (id_track,))
```

## 3. Eliminación de f-strings Innecesarios

<img width="1063" height="535" alt="Captura de pantalla 2025-12-07 193556" src="https://github.com/user-attachments/assets/a38ae8ae-10b3-46bf-810b-121f689c1723" />

Se realizó una revisión de las cadenas de registro (logs) y salidas de depuración. Se detectó el uso incorrecto de f-strings (cadenas de formato) en lugares donde no existía interpolación de variables.

Aunque el impacto en rendimiento es marginal, el uso de f"..." sin llaves {} envía una señal confusa al lector del código, sugiriendo que hay datos dinámicos cuando en realidad es un texto estático.

Se eliminó el prefijo f en los siguientes mensajes de depuración para convertirlos en cadenas literales estándar:
### Caso 1

**Antes:**
``` python
print(f"--> [DEBUG] No hay canciones recientes.")
```

**Después:**
``` python
print("--> [DEBUG] No hay canciones recientes.")
```

### Caso 2

**Antes:**
``` python
print(f"--> [DEBUG] No se pudo determinar género.")
```

**Después:**
``` python
print("--> [DEBUG] No se pudo determinar género.")
```

### Caso 3

**Antes:**
``` python
print(f"--> [DEBUG] No se encontraron coincidencias por likes (o no hay suficientes datos).")
```

**Después:**
``` python
print("--> [DEBUG] No se encontraron coincidencias por likes (o no hay suficientes datos).")
```

## 4. Conclusión Técnica

<img width="1406" height="188" alt="Captura de pantalla 2025-12-07 193653" src="https://github.com/user-attachments/assets/4581391b-7f95-4491-a548-3a356dd782b3" />

<img width="733" height="682" alt="Captura de pantalla 2025-12-07 193728" src="https://github.com/user-attachments/assets/84a65ad2-d134-40bd-b051-174c2b2abab2" />

La refactorización ejecutada proporciona beneficios inmediatos y a largo plazo para el microservicio:

-   **Consistencia Cognitiva:** Al eliminar la mezcla de camelCase y snake_case, el desarrollador no necesita adivinar cómo se escribe una variable.
-   **Prevención de Errores:** La normalización reduce la probabilidad de errores tipográficos al invocar funciones con argumentos nombrados (kwargs).
-   **Limpieza de Logs:** La eliminación de f-strings redundantes simplifica la sintaxis y evita distracciones durante la depuración.
-   **Mantenibilidad:** El código ahora cumple estrictamente con PEP 8, lo que permite la integración fluida con herramientas de análisis estático (linters) en el futuro.

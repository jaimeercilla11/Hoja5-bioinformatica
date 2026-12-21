# Hoja de ejercicios 5 - Bioinformática

El cuaderno `hoja5.ipynb` trabaja con árboles filogenéticos y secuencias de citocromo c:

| Ejercicio | Contenido |
|---|---|
| 1 | Lectura, análisis y modificación de un árbol Newick con Biopython. |
| 2 | Alineamiento de secuencias con MUSCLE, matriz de distancias y árboles UPGMA. |
| 3 | Generación de una secuencia de ratón hipermutada, alineamiento y comparación de árboles. |

Las secuencias de entrada están en `datos/`. Los alineamientos de `resultados/` están versionados para poder consultarlos sin instalar MUSCLE.

## Secuencias

Las 8 secuencias de citocromo c de `datos/citocromo_c.fasta` proceden de UniProt:

| Especie | Acceso |
|---|---|
| Humano (*Homo sapiens*) | P99999 |
| Chimpancé (*Pan troglodytes*) | P99998 |
| Perro (*Canis lupus familiaris*) | P00011 |
| Ratón (*Mus musculus*) | P62897 |
| Pollo (*Gallus gallus*) | P67881 |
| Rana (*Xenopus laevis*) | Q6NTN0 |
| Atún (*Katsuwonus pelamis*) | P00025 |
| Levadura (*Saccharomyces cerevisiae*) | P00044 |

## Requisitos

Instala las dependencias de Python:

```bash
python -m pip install -r requirements.txt
```

Se usan Biopython, SciPy, Matplotlib, pandas, python-dotenv y Jupyter.

## Instalar y configurar MUSCLE 5.3

Descarga MUSCLE 5.3 desde [la página oficial de la versión](https://github.com/rcedgar/muscle/releases/tag/v5.3). En Windows, descarga `muscle-win64.v5.3.exe` y guárdalo fuera de este repositorio. Copia `.env.example` a `.env` y establece en `MUSCLE_EXE` la ruta a ese ejecutable, por ejemplo:

```dotenv
MUSCLE_EXE=C:/ruta/a/muscle-win64.v5.3.exe
```

También se puede dejar `MUSCLE_EXE` sin configurar si el comando `muscle` está disponible en `PATH`. MUSCLE solo hace falta para regenerar los alineamientos; los archivos versionados de `resultados/` se pueden consultar sin él.

## Ejecutar el cuaderno

Abre `hoja5.ipynb` desde la raíz del proyecto en Jupyter o en VS Code con soporte para cuadernos, selecciona un entorno con los requisitos instalados y ejecuta todas las celdas en orden (Restart & Run All). La ejecución genera el FASTA hipermutado en `datos/` y los alineamientos en `resultados/`.

## Nota sobre UPGMA

`Bio.Phylo.TreeConstruction` llama `upgma` a un método que en realidad hace WPGMA (media simple de distancias). En cambio, `scipy.cluster.hierarchy.linkage(method="average")` hace UPGMA ponderando por el tamaño de los grupos. Por eso las alturas pueden diferir un poco aunque las agrupaciones coincidan.
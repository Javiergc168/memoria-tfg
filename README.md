# Memoria TFG (GEP)

Repositori de la documentacio del TFG en LaTeX, organitzat per lliuraments de GEP.

## Estructura

```text
memoria-tfg/
├── context.md
├── main.tex
├── .gitignore
├── README.md
├── latex/
│   ├── preamble.tex
│   └── portada.tex
├── bibliografia/
│   └── bibliografia.bib
└── lliuraments/
	├── L1-contextualitzacio-abast/
	│   ├── main.tex
	│   ├── seccions/
	│   └── figures/
	├── L2-planificacio-temporal/
	│   ├── main.tex
	│   ├── seccions/
	│   └── figures/
	├── L3-pressupost-sostenibilitat/
	│   ├── main.tex
	│   ├── seccions/
	│   └── figures/
	├── L4-integracio-final/
	│	├── main.tex
	│	├── seccions/
	│	└── figures/
	└── Seguiment/
		├── main.tex
		└── seccions/
```

## Que hi ha en cada carpeta

- `latex/`: format comu de documents (paquets, marges, hiperlinks, portada).
- `bibliografia/`: base de dades BibTeX compartida entre lliuraments.
- `lliuraments/L*/main.tex`: document compilable de cada lliurament.
- `lliuraments/L*/seccions/`: apartats separats per facilitar redaccio i revisio.
- `lliuraments/L*/figures/`: imatges i diagrames de cada lliurament.

## Workflow recomanat

1. Escriu o actualitza contingut dins del lliurament corresponent (`L1`, `L2`, `L3` o `L4`).
2. Afegeix figures a la carpeta `figures/` del mateix lliurament.
3. Afegeix o actualitza referencies a `bibliografia/bibliografia.bib`.
4. Compila nomes el `main.tex` del lliurament que estas treballant.
5. Revisa PDF, corregeix, i fes commit quan la versio sigui estable.

## Compilacio

### Lliurament 1

```bash
cd lliuraments/L1-contextualitzacio-abast
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

### Lliurament 2

```bash
cd lliuraments/L2-planificacio-temporal
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

### Lliurament 3

```bash
cd lliuraments/L3-pressupost-sostenibilitat
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

### Lliurament 4

```bash
cd lliuraments/L4-integracio-final
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

### Informe de seguiment

```bash
cd lliuraments/Seguiment
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

## Neteja d'auxiliars

Des de la carpeta d'un lliurament:

```bash
latexmk -c
```

## Normes de redaccio i coherencia

- No inventar dades, costos, hores, dates o referencies.
- Marcar explicitament la informacio pendent de confirmar.
- Mantenir el mateix sistema de citacio a tots els lliuraments.
- Incorporar feedback entre lliuraments, especialment de cara a L4.

## Identificacio de text generat per Copilot

- Qualsevol plantilla o redaccio inicial generada per Copilot dins `lliuraments/` porta una marca a la primera linia:

```tex
% COPILOT-DRAFT: ...
```

- Quan vulguis donar una seccio per tancada i 100% revisada per tu, pots eliminar aquesta marca del fitxer corresponent.

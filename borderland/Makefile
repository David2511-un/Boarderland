# Variabile de configurare
VENV := .venv
PYTHON := $(VENV)/bin/python
PIP := $(VENV)/bin/pip
MAIN_SCRIPT := main.py

.PHONY: help setup run lint format test clean

# Comanda implicită (când rulezi doar `make`)
help:
	@echo "Comenzi disponibile pentru proiectul Arcade:"
	@echo "  make setup   - Creeaza mediul virtual (.venv) si instaleaza librariile"
	@echo "  make run     - Porneste jocul"
	@echo "  make lint    - Verifica erorile de stil/sintaxa cu ruff"
	@echo "  make format  - Formateaza automat codul cu ruff"
	@echo "  make test    - Ruleaza testele unitare cu pytest"
	@echo "  make clean   - Sterge fisierele temporare si cache-ul"

# Creează virtual environment și instalează dependențele
setup:
	python3 -m venv $(VENV)
	$(PIP) install --upgrade pip
	$(PIP) install -r requirements.txt
	@echo "Mediul este gata! Ruleaza 'make run' pentru a porni jocul."

# Rulează jocul folosind Python-ul din mediul virtual
run:
	$(PYTHON) $(MAIN_SCRIPT)

# Verifică codul
lint:
	$(VENV)/bin/ruff check .

# Formatează codul
format:
	$(VENV)/bin/ruff format .

# Rulează testele
test:
	$(VENV)/bin/pytest

# Curăță fișierele generate automat
clean:
	rm -rf __pycache__ .pytest_cache .ruff_cache
	find . -type d -name "__pycache__" -exec rm -rf {} +
	@echo "Curatenie efectuata."

# Șterge complet inclusiv mediul virtual
distclean: clean
	rm -rf $(VENV)
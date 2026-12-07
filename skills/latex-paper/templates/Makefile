# =============================================================================
# Makefile for LaTeX Paper Automation
# =============================================================================

MAIN = main
OUTPUTS_DIR = outputs
FINAL_DIR = $(OUTPUTS_DIR)/final
INTERMEDIATE_DIR = $(OUTPUTS_DIR)/intermediate
SCRIPTS_DIR = scripts

PDF_OUT = $(FINAL_DIR)/$(MAIN).pdf
DOCX_OUT = $(FINAL_DIR)/$(MAIN).docx
HTML_OUT = $(FINAL_DIR)/$(MAIN).html

.PHONY: all pdf docx html verify clean distclean watch

all: pdf docx html

# Build PDF using latexmk with separated intermediate and final output directories
pdf:
	@mkdir -p $(FINAL_DIR) $(INTERMEDIATE_DIR)
	latexmk -pdf -auxdir=$(INTERMEDIATE_DIR) -outdir=$(FINAL_DIR) -synctex=1 -interaction=nonstopmode $(MAIN).tex
	@mv -f $(FINAL_DIR)/$(MAIN).synctex.gz $(INTERMEDIATE_DIR)/ 2>/dev/null || true
	@echo "Built finalized PDF: $(PDF_OUT)"

# Continuous compilation watch mode
watch:
	@mkdir -p $(FINAL_DIR) $(INTERMEDIATE_DIR)
	latexmk -pdf -pvc -auxdir=$(INTERMEDIATE_DIR) -outdir=$(FINAL_DIR) -synctex=1 -interaction=nonstopmode $(MAIN).tex

# Export to Word (.docx) using pandoc with citation processing
docx:
	@mkdir -p $(FINAL_DIR)
	pandoc $(MAIN).tex \
		--from latex \
		--to docx \
		--output $(DOCX_OUT) \
		--bibliography=references.bib \
		--citeproc \
		--standalone
	@echo "Exported finalized Word document: $(DOCX_OUT)"

# Export to HTML (.html) using pandoc with MathJax and citations
html:
	@mkdir -p $(FINAL_DIR)
	pandoc $(MAIN).tex \
		--from latex \
		--to html5 \
		--output $(HTML_OUT) \
		--bibliography=references.bib \
		--citeproc \
		--standalone \
		--mathjax
	@echo "Exported finalized HTML document: $(HTML_OUT)"

# Verify experiment run provenance against runs.json
verify:
	@if [ -f $(SCRIPTS_DIR)/sync_runs.py ]; then \
		python3 $(SCRIPTS_DIR)/sync_runs.py verify; \
	elif [ -f sync_runs.py ]; then \
		python3 sync_runs.py verify; \
	else \
		echo "Notice: sync_runs.py not found in paper directory."; \
	fi

# Clean intermediate step artifacts while preserving final deliverables
clean:
	@if command -v latexmk >/dev/null 2>&1; then \
		latexmk -c -auxdir=$(INTERMEDIATE_DIR) -outdir=$(FINAL_DIR) $(MAIN).tex 2>/dev/null || true; \
	fi
	rm -rf $(INTERMEDIATE_DIR)
	@echo "Cleaned intermediate build artifacts."

# Clean all generated outputs (both intermediate and final)
distclean:
	@if command -v latexmk >/dev/null 2>&1; then \
		latexmk -C -auxdir=$(INTERMEDIATE_DIR) -outdir=$(FINAL_DIR) $(MAIN).tex 2>/dev/null || true; \
	fi
	rm -rf $(OUTPUTS_DIR)
	@echo "Removed all generated artifacts in $(OUTPUTS_DIR)/."

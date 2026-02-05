# CLAUDE.md - AI Assistant Guidelines

This document provides guidance for AI assistants working on the nbastuff project.

## Project Overview

**nbastuff** is a data science project for building predictive models using NBA (National Basketball Association) data. The project uses both Python and R for statistical modeling and machine learning.

### Current Status

This is an early-stage project in the planning/setup phase. The codebase is minimal and awaiting implementation.

## Repository Structure

```
nbastuff/
├── README.md          # Project description
├── CLAUDE.md          # This file - AI assistant guidelines
└── .git/              # Git repository
```

### Recommended Directory Structure (As Project Grows)

```
nbastuff/
├── data/              # Raw and processed datasets
│   ├── raw/           # Original data files (do not modify)
│   └── processed/     # Cleaned/transformed data
├── notebooks/         # Jupyter/R notebooks for exploration
├── src/               # Source code
│   ├── python/        # Python modules
│   └── r/             # R scripts
├── models/            # Trained model artifacts
├── tests/             # Test files
├── docs/              # Documentation
├── requirements.txt   # Python dependencies
├── renv.lock          # R dependencies (if using renv)
└── README.md
```

## Technology Stack

### Languages
- **Python** - Primary language for ML/data processing
- **R** - Statistical analysis and visualization

### Expected Libraries (To Be Configured)
- Python: pandas, numpy, scikit-learn, nba_api
- R: tidyverse, caret, ggplot2

## Development Workflows

### Getting Started

1. Clone the repository
2. Set up Python environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   pip install -r requirements.txt
   ```
3. Set up R environment (if using R):
   ```bash
   Rscript -e "renv::restore()"
   ```

### Running Code

When project code exists:
```bash
# Python scripts
python src/python/script_name.py

# R scripts
Rscript src/r/script_name.R

# Jupyter notebooks
jupyter notebook notebooks/
```

### Testing

```bash
# Python tests (when configured)
pytest tests/

# R tests (when configured)
Rscript -e "testthat::test_dir('tests/')"
```

## Code Conventions

### Python
- Follow PEP 8 style guidelines
- Use type hints for function signatures
- Docstrings in Google or NumPy format
- Variable names: `snake_case`
- Class names: `PascalCase`

### R
- Follow tidyverse style guide
- Use `<-` for assignment
- Variable names: `snake_case`
- Function names: `snake_case`

### General
- Write descriptive commit messages
- Keep functions focused and small
- Document non-obvious logic with comments
- Include docstrings/roxygen comments for public functions

## Data Handling Guidelines

- Never commit large data files to git
- Use `.gitignore` for data files (csv, xlsx, rds, pkl)
- Document data sources in README or dedicated docs
- Keep raw data immutable - create processed copies

## Git Workflow

### Branch Naming
- Features: `feature/description`
- Bugfixes: `fix/description`
- Documentation: `docs/description`

### Commit Messages
Use clear, descriptive messages:
```
Add player statistics fetcher
Fix data preprocessing null handling
Update model training pipeline
```

## AI Assistant Instructions

When working on this project:

1. **Respect the dual-language nature** - This project uses both Python and R. Consider which is most appropriate for each task.

2. **Data-first approach** - NBA analysis requires clean, well-structured data. Prioritize data quality.

3. **Reproducibility** - Ensure analyses can be reproduced:
   - Set random seeds
   - Document data sources
   - Version dependencies

4. **Start simple** - Build basic models before complex ones.

5. **Testing** - Write tests for data processing functions and model utilities.

6. **Documentation** - Keep README and code comments up to date as the project evolves.

### Common Tasks

- **Fetching NBA data**: Use `nba_api` Python package or web scraping with proper rate limiting
- **Data cleaning**: Handle missing values, standardize column names
- **Feature engineering**: Create derived statistics (per-game averages, advanced metrics)
- **Modeling**: Start with baseline models before complex architectures

## Troubleshooting

### Common Issues

- **API rate limits**: NBA data APIs may have rate limits. Implement delays between requests.
- **Data format changes**: NBA data sources may change structure between seasons.
- **Package conflicts**: Keep Python and R environments isolated.

## Contributing

1. Create a feature branch
2. Make changes with clear commits
3. Ensure code follows conventions
4. Update documentation as needed
5. Submit pull request with description

## Resources

- [NBA API Documentation](https://github.com/swar/nba_api)
- [Basketball Reference](https://www.basketball-reference.com/)
- [Python Data Science Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/)
- [R for Data Science](https://r4ds.had.co.nz/)

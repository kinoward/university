# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

This is a personal academic documentation repository used to store university coursework materials. It contains experiment reports, study notes, and review materials primarily for electronics and semiconductor engineering courses. All content is written in Simplified Chinese.

## Repository Structure

```
university/
├── README.md                          # Brief project description (Chinese)
├── CLAUDE.md                          # This file
├── 2017年12月实验报告/                 # December 2017 Experiment Reports
│   ├── EDA实验报告.md                 # EDA (Electronic Design Automation) report
│   ├── PCB实验报告.md                 # PCB design experiment report
│   └── 半导体器件实验.md              # Semiconductor device experiments
└── 201801/                            # January 2018 Materials
    └── 光电子复习题.md                # Photonics review questions
```

### Directory Naming Convention

Directories are named by semester/time period:
- `YYYY年MM月...` format for dated collections (e.g., `2017年12月实验报告`)
- `YYYYMM` format for monthly materials (e.g., `201801`)

## Content Types

- **实验报告 (Experiment Reports)**: Lab reports documenting experiments, procedures, and results
- **复习题 (Review Questions)**: Study materials and review questions for exams
- **复习资料 (Review Materials)**: General study resources

## Working with This Repository

### Adding New Materials

1. Create a new directory following the naming convention appropriate for the time period or course
2. Add Markdown (`.md`) files for new documents
3. Use descriptive Chinese filenames that reflect the content

### File Format

All documents use Markdown format (`.md`). There is no build process, compilation, or test suite — this is a pure documentation repository.

### Commit Message Style

Based on existing history, commit messages are written in Chinese and are brief:
- `add 光电子复习资料` — adding new materials
- `更改了文件结构` — structural changes
- `返璞归真` — reverting/simplifying

## No Build, Test, or Lint Steps

This repository has:
- No package manager (no `package.json`, `pyproject.toml`, etc.)
- No build system
- No test framework
- No linting or formatting tools

There are no commands to run for building, testing, or linting.

## Git Workflow

- **Main branch**: `master`
- **Feature branches**: Use `claude/<description>` naming pattern
- Remote: configured via local proxy

## Language

All document content is in **Simplified Chinese (简体中文)**. Commit messages and filenames also use Chinese where appropriate.

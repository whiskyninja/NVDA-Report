# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a financial reporting repository containing pre-generated stock analysis reports. It archives self-contained HTML dashboards and raw Excel data for NVDA and QQQ stock analysis. There is no build system, test suite, or backend — all files are static outputs.

## Repository Contents

| File | Description |
|------|-------------|
| `NVDA_Report_Last5.html` | NVDA trading summary for the last 5 trading days (P&L, trade stats, volume/currency breakdown) |
| `QQQ_report.html` | QQQ 1-year interactive price history (Chart.js chart, OHLCV data table, statistical summary) |
| `QQQ_過去一年股價.xlsx` | Raw QQQ OHLCV data in Excel format (source data for the HTML report) |

## Report Architecture

Each HTML report is **completely self-contained** — all CSS and JavaScript (including Chart.js via CDN or inline) are embedded directly in the file. There is no external dependency or template system.

- **Styling:** Dark-theme financial dashboard (`#0a0a0a` / `#141414` backgrounds), CSS Grid and Flexbox layouts
- **Interactivity:** Tab-switching UI and Chart.js line charts driven by hardcoded data arrays in `<script>` tags
- **Language:** Traditional Chinese (zh-TW) UI labels and headings
- **Data:** Stock prices and trade records are hardcoded inline — reports are snapshots, not live-connected

## Conventions for New Reports

When adding a new HTML report, follow the existing pattern:
1. Embed all styles in a `<style>` block in `<head>`
2. Embed all data and Chart.js logic in a `<script>` block before `</body>`
3. Use the same dark-theme color palette for visual consistency
4. Keep the file entirely self-contained (no external CSS/JS files committed alongside it)
5. Name Excel source files with descriptive Chinese or English names matching the report subject

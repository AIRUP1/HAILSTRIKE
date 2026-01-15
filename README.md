# Texas Hail Damage Map Generation Tool

## Overview
This tool is designed to help generate and visualize hail damage areas in Texas, specifically for the Wylie, Prosper, and Dallas regions. It uses map data, community discussions, and business listings to highlight recent hail-affected zones and relevant reports.

## Features
- **Multiple Data Sources**: Google Maps, NOAA weather data, local news, and community forums
- **Social Media Integration**: Facebook Groups, Nextdoor hailstorm discussions
- **Location-Specific**: Pre-configured for Wylie, Prosper, and Dallas, TX
- **Hail Damage Area Mapping**: Marks and exports regions affected by hail
- **Data Export**: CSV and SQLite database storage
- **Anti-Detection**: Random user agents, configurable delays, and proxy support for web data access

## Quick Start

### 1. Setup
```bash
python setup.py
```

### 2. Run Interactive Damage Mapper
```bash
python hail_damage_mapper.py
```

### 3. Automated Area Generation
```bash
python quick_hail_map.py
```

## Usage

### Interactive Mode
The interactive mode will guide you through:
1. **Location Selection**: Choose from Wylie, Prosper, or Dallas
2. **Map Source**: Select Google Maps, NOAA, or both
3. **Damage Area Settings**: Set hail size thresholds or reporting window
4. **Results Limit**: Set maximum number of areas or reports

### Quick Mode
Automatically maps all locations using default settings for recent hail events.

## Hail Damage Search Inputs

- hail storm area
- hail damage reports
- severe weather map
- hail event tracker
- observed hail impact
- NOAA hail storm zone
- local damage report
- insurance claim region

## Output Files

### CSV Export
- `hail_damage_[location]_[timestamp].csv`
- Contains all gathered and mapped hail event data

### Database
- `hail_damage_data.db` (SQLite)
- Persistent storage for all hail event records

### Logs
- `hail_mapper.log`
- Detailed logging of mapping and data-collection activities

## Configuration

### User Agents
Randomly rotates between different browser user agents to avoid detection during data gathering.

### Delays
Configurable delays between web requests (3-7 seconds by default).

### Headless Mode
Runs the map generation in headless mode by default for performance.

## Requirements

- Python 3.7+
- Chrome browser
- ChromeDriver (installed automatically)
- Internet connection

## Dependencies

- requests
- selenium
- beautifulsoup4
- lxml
- pandas
- urllib3
- webdriver-manager

## Legal Notice

This tool is for educational and research purposes only. Always respect website terms of service, privacy policies, and relevant laws. Use responsibly and ethically.

## Support

For issues or questions, please check the logs and ensure all dependencies are properly installed.

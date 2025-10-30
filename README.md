# Kanto Horde — Meowth AoE Simulator

A static tool for PokeMMO treasure hunters to determine which Pokémon in a horde will survive a Meowth's Hyper Voice (or any AoE Special Attack) so you can focus encounters on high-value targets.

## Overview

This repository hosts a single-page web app that simulates damage against every possible level, IV, and nature combination for each Pokémon in the Kanto horde roster. By modelling over 25,000 outcomes per target, the app highlights the combinations that survive your Meowth's attack and surfaces the most promising catches.

Open `index.html` in any modern browser and the calculator is ready to use—no build step or server required.

## Features

- **Fully client-side:** All calculations run in the browser with zero external dependencies.
- **Flexible attacker setup:** Configure Meowth's level, nature, IV/EV spread, move power, and held item multiplier.
- **Horde selector:** Browse an extensive list of Kanto hordes and multi-select the ones you want to evaluate.
- **Ideal filtering:** Narrow results to a target survival percentage range when you want exactly one or two Pokémon to remain.
- **Smart suggestions:** Get automatic recommendations for hordes with the lowest survival rates under your current configuration.
- **Detailed results table:** Sortable columns for location, levels, survivors, survival percentage, remaining HP ranges, and strategy tags.
- **CSV export:** Download the current table for offline analysis or sharing with teammates.
- **Transparent methodology:** Includes the full damage and stat formulas used to produce the outcomes.

## Getting Started

1. Clone or download this repository.
2. Open `index.html` in your preferred browser (Chrome, Firefox, Edge, or Safari).
3. Start configuring your Meowth and exploring hordes—no additional setup is necessary.

## Usage

1. **Configure the attacker:** Adjust level, nature, IV/EV line, move power, and held item multiplier in the left panel.
2. **Choose hordes:** Use the multi-select list (Ctrl/Cmd or Shift click) to pick one or more horde locations.
3. **Run the simulation:** Click **Run Simulation** to evaluate every combination. A loading indicator will appear while the calculations complete.
4. **Review the summary:** The banner highlights whether any targets survive and provides quick guidance on the results.
5. **Filter (optional):** Enable Ideal Filtering to limit results to hordes within a desired survival percentage range.
6. **Inspect suggestions:** The suggestion box ranks hordes that best fit your current configuration, helping you decide where to hunt next.
7. **Export data:** Click **Download CSV** to save the current results table for later reference.

## Data & Methodology

- Uses curated base HP and Special Defense stats for every Pokémon available in the Kanto horde list.
- Evaluates the full 32×32 IV grid and all 25 natures for each level reported in a horde.
- Applies deterministic damage calculations with configurable minimum and maximum damage ratios and AoE multipliers.
- Highlights minimum and maximum remaining HP across all surviving combinations so you can gauge how close each target is to fainting.

## Contributing

Bug reports, suggestions, and pull requests are welcome. Please keep changes focused and follow the existing code style.

## Disclaimer

This project is a fan-made utility intended for educational and planning purposes. PokeMMO and all Pokémon names are trademarks of their respective owners.

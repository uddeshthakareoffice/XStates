# Select Location (XStates)

An interactive React location selection component that dynamically populates **Country**, **State**, and **City** dropdown menus using API data.

## Features
- Cascading dropdowns (`Select State` disabled until a country is chosen; `Select City` disabled until a state is chosen).
- Automatically resets dependent dropdowns when a parent selection changes.
- Displays the selected location in the format: `You selected City, State, Country`.
- Includes explicit `key` and `value` attributes on all `<option>` elements for Cypress compatibility.

## API Endpoints Used
- **Countries:** `https://location-selector.labs.crio.do/countries`
- **States:** `https://location-selector.labs.crio.do/country={countryName}/states`
- **Cities:** `https://location-selector.labs.crio.do/country={countryName}/state={stateName}/cities`

## Run Locally
```bash
npm install
npm run dev
```
"# XStates" 

# AutoVin - Free VIN Decoder

## Overview
AutoVin is a free Vehicle Identification Number (VIN) lookup page. It gathers free public information about a VIN and shows it in one report. Everything runs in the browser; there is no backend.

## Features
- **Vehicle details:** make, model, year, trim, body, engine, transmission, airbags, manufacturer and plant (NHTSA vPIC decode)
- **Recalls:** open and past NHTSA recall campaigns for the model-year, with park-outside and over-the-air flags
- **Complaints & crash reports:** owner complaints for the model-year, with crash, fire, injury and death counts and the most recent crash reports
- **Safety ratings:** NHTSA crash-test ratings per body variant
- **Title, salvage & accident history:** links to NICB VINCheck, the DOJ list of NMVTIS providers, and free-check sites (EpicVIN, ClearVin, GoodCar). No free API gives title or accident history for a VIN, so these must be checked by hand.
- Responsive layout that works on mobile and desktop

## How to Use
1. Enter a 17-character VIN in the input field
2. Click "Check VIN"
3. Review the vehicle details, then the recall, complaint, rating and title sections. Recalls, complaints and ratings load after the vehicle details.

## Limits
- Recalls, complaints and safety ratings are for the whole model-year, not the specific VIN. Check your VIN with NHTSA to confirm open recalls.
- Crash and fire complaints are owner claims, not verified accidents.
- Title status (clean, salvage, rebuilt) is not shown. Use the links in the title section.

## API Usage
All data comes from free public APIs. None needs an API key.

- [NHTSA vPIC](https://vpic.nhtsa.dot.gov/api/): vehicle decode
  ```
  https://vpic.nhtsa.dot.gov/api/vehicles/decodevinvalues/{VIN}?format=json
  ```
- [NHTSA Recalls](https://api.nhtsa.gov/): recalls by make, model and model-year
  ```
  https://api.nhtsa.gov/recalls/recallsByVehicle?make={make}&model={model}&modelYear={year}
  ```
- NHTSA Complaints: `https://api.nhtsa.gov/complaints/complaintsByVehicle?make=&model=&modelYear=`
- NHTSA Safety Ratings: `https://api.nhtsa.gov/SafetyRatings/modelyear/{year}/make/{make}/model/{model}`

## Development
```bash
# Open index.html in your browser
# No build step required - pure HTML/JS
```

## License
This project is open source. Feel free to fork and modify.

## Credits
- Data provided by NHTSA vPIC API
- Built with HTML, CSS, and vanilla JavaScript
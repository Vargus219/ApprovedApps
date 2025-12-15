# Searchable Database Website

A dynamic, responsive web application that presents Google Sheets data as a searchable database with real-time filtering and sorting capabilities.

## Features

- **Real-time Search**: Search across all columns simultaneously
- **Column Filters**: Dropdown filters for columns with manageable unique values
- **Sortable Columns**: Click any column header to sort ascending/descending
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Beautiful gradient design with smooth animations
- **Live Data**: Fetches data directly from your published Google Sheet
- **Statistics**: Shows total records and filtered results count

## How It Works

The website fetches CSV data from a published Google Sheet and presents it in an interactive table format. Users can:

1. Search for any text across all columns
2. Filter by specific column values using dropdown menus
3. Sort data by clicking column headers
4. View statistics about the dataset

## Data Source

The application pulls data from this Google Sheet:
https://docs.google.com/spreadsheets/d/e/2PACX-1vRSJyUeogGoFWTFd4kC6Dcelfee3mGHjy3XVrBtrhkIxt_oph2Qddbh14Au8EjMVQe2-CXjqBipVdtW/pub?output=csv

## Usage

Simply open `index.html` in any modern web browser. The page will:
1. Automatically fetch the latest data from the Google Sheet
2. Parse and display it in a searchable table
3. Enable all search and filter functionality

## Updating Data

To update the displayed data:
1. Make changes to your Google Sheet
2. Ensure the sheet is published to the web (File > Share > Publish to web > CSV)
3. Refresh the webpage

The website will always fetch the latest published version of your sheet.

## Customization

To use with a different Google Sheet:

1. Open `index.html` in a text editor
2. Find the `CSV_URL` constant in the JavaScript section
3. Replace it with your sheet's published CSV URL
4. Save and reload

## Browser Compatibility

Works with all modern browsers:
- Chrome/Edge (recommended)
- Firefox
- Safari
- Opera

## Technical Details

- **Pure HTML/CSS/JavaScript**: No dependencies or build process required
- **Client-side Processing**: All data parsing and filtering happens in the browser
- **CSV Parser**: Custom CSV parser handles quoted values and special characters
- **Responsive Layout**: Mobile-first design with flexbox and media queries

## Deployment

To deploy this website:

### Option 1: GitHub Pages
1. Push this repository to GitHub
2. Go to Settings > Pages
3. Select your branch and root folder
4. Your site will be available at `https://yourusername.github.io/reponame`

### Option 2: Netlify
1. Drag and drop the folder to Netlify
2. Your site will be instantly deployed

### Option 3: Any Web Host
Upload `index.html` to any web hosting service

## License

Free to use and modify for any purpose.

# Medicine Quality Monitoring Backend

This project is a backend service for monitoring the quality of medicines. It is built using Django and provides APIs for managing medicine data, importing data from various sources, and user management.

## Project Structure
- `medicine_backend/` - Main Django project folder
- `medicines/` - Django app for medicine-related models, views, and management commands
- `db.sqlite3` - SQLite database file
- `manage.py` - Django management script

## Features
- CRUD operations for medicines
- Import data from API, CSV, and JSON
- User authentication and management
- Admin interface for managing medicines

## Setup Instructions
1. **Install dependencies**:
   ```powershell
   pip install -r requirements.txt
   ```
2. **Apply migrations**:
   ```powershell
   python manage.py migrate
   ```
3. **Run the development server**:
   ```powershell
   python manage.py runserver
   ```

## Importing Data
Use the following management commands to import data:
- `import_api` - Import data from an external API
- `import_csv` - Import data from a CSV file
- `import_json` - Import data from a JSON file

Example:
```powershell
python manage.py import_csv <path_to_csv_file>
```

## License
This project is licensed under the MIT License.

## Author
Hemanth kumar Anguru

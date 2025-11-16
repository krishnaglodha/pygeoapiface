# pygeoapi Config Generator

A React + Bootstrap based application for managing pygeoapi configuration files.

## Features

- Upload existing `.yml` configuration files
- Edit configuration through user-friendly forms
- Four main sections: Server, Logging, Metadata, and Resources
- Export modified configuration as YAML file
- Add/remove resources dynamically

## Getting Started

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

## Usage

1. Upload your existing `pygeoapi.config.yml` file
2. Navigate through the tabs to edit different sections
3. Make your changes in the form fields
4. Click "Export YAML" to download the updated configuration

## Configuration Sections

- **Server**: Host, port, URL, CORS settings, and limits
- **Logging**: Log level and file path configuration
- **Metadata**: Service identification and contact information
- **Resources**: Manage collections and processes

## Sample Configuration

A sample `pygeoapi.config.yml` file is included in the repository for testing.
## Navigation and search

### 1. User login
- **Requirement ID**: admin-01
- **Description**: GBL Admin shall allow curators to securely log in to manage records.
- **Acceptance Criteria**:
  - Curators can log in using their institutional email.
  - Authentication must be handled via the *central Authentication Service.*
  - The system should log all login attempts.
- **Dependencies**: Relies on the *Authentication Service* for credential verification.

### 2. Dashboard view
- **Requirement ID**: admin-02
- **Description**: A dashboard that provides an overview of records and quick access to administrative tools.
- **Acceptance Criteria**:
  - Dashboard loads within 5 seconds upon login.
  - Displays a list of recent records and links to administrative tools.

### 3. Text search
- **Requirement ID**: admin-03
- **Description**: Enable curators to perform a free text search across all metadata fields.
- **Acceptance Criteria**:
  - Returns relevant search results within 5 seconds.
  - Supports partial text input and common search operators.

### 4. Faceted search
- **Requirement ID**: admin-04
- **Description**: Provide curators with faceted search capabilities to filter records efficiently.
- **Acceptance Criteria**:
  - Facets accurately reflect the counts of underlying data.
  - Users can apply multiple facets simultaneously.
- **Facets Include**:
  - Date Created, Publication State, Date Accessioned, Resource Class, Provider, Accrual Method, Public/Restricted, Member Of, Resource Type, Georeferenced.

### 5. Map search
- **Requirement ID**: admin-05
- **Description**: An map interface that allows users to define a geographic extent for their search
- **Acceptance Criteria**:
  - Users can pan and zoom a map to redefine a geographic extent
  - The bounding box is visible when the user hovers over an item in the result list
  - The map displays centerpoints of each item's bounding box in 
  - The centerpoint of an item's bounding box is a clickable point that directs the user to the item page

### 6. Advanced search
- **Requirement ID**: admin-06
- **Description**: An advanced search form that allows curators to perform complex queries.
- **Acceptance Criteria**:
  - Users can construct queries using multiple fields
  - The form supports dropdowns for field selection.
- **Fields Include**:
  - Resource Class, Provider, Date Accessioned, Code, Is Part Of, Member Of, Resource Type, Format, Suppressed, Child Record, Georeferenced.

## Batch Import and Export

### 7. Batch CSV record import
- **Requirement ID**: admin-07
- **Description**: Curators can import records in bulk using a templated CSV format.
- **Acceptance Criteria**:
  - The system validates the format and content of the CSV file before import.
  - Provides a report on the success/failure of record imports.

### 8. Batch CSV record export
- **Requirement ID**: admin-08
- **Description**: Enable curators to export records in a templated CSV format.
- **Acceptance Criteria**:
  - Exported CSV files must match the specified template format.
  - Curators can select which records to export based on search results or filters.

### 9. Batch JSON record import
- **Requirement ID**: admin-09
- **Description**: Curator uploads individual JSONs in the OGM Aardvark schema to the database
- **Acceptance Criteria**:
  - The imported JSONs result in valid records in the database

### 10. Batch JSON record export
- **Requirement ID**: admin-10
- **Description**: Curator exports database records as OGM Aardvark JSONs
- **Acceptance Criteria**:
  - The exported JSONs are valid, individual OGM Aardvark schema files


## Record Management

### 11. Manual record management
- **Requirement ID**: admin-11
- **Description**: Curators can use a form-based interface to create, update, publish, and delete a record.
- **Acceptance Criteria**:
  - Curators can create and save records with minimum required values
  - Dropdown values are available for selected fields with controlled vocabularies: `Resource Class`, `Access Rights`, `Theme`, `Reference URIs`
  - Curators can update values for existing records
  - Curators can publish and unpublish items to the BTAA Geoportal
  - Curators can delete records

### 12. Access Links
- **Requirement ID**: admin-12
- **Description**: Restricted insitutional access and multiple download links
- **Acceptance Criteria**:
  - Curators can manually attach multiple links for restricted institutional access links
  - Curators can manually attach multiple links for file downloads, including multiple files with the same or different formats
  - Curators can batch create multiple links with a CSV upload
  - Curators can batch delete multiple links with a CSV upload


## Asset management

### 13. Manual upload of assets
- **Requirement ID**: admin-13
- **Description**: Interface for uploading objects and attaching them to metadata record
- **Acceptance Criteria**:
  - Curators can manually upload and attach a dataset or image file for public download
  - Curatos can manually upload and attach a text file for supplemental metadata views
  - Curators can manually upload and attach a PM Tile for data previews

### 14. Image derivatives
- **Requirement ID**: admin-14
- **Description**: Function to process image files for thumbnail display 
- **Acceptance Criteria**:
  - Curators can manually upload an image for thumbnail
  - Curators can harvest one or more thumbnails from externally hosted sources.

## Field Transformations

### 15. Transform database records into OGM Aardvark JSON
- **Requirement ID**: admin-15
- **Description**: Converts metadata entered via CSV or form interface into OGM Aardvark JSONs 
- **Acceptance Criteria**:
  - CSV headers and form field aliases convert to the proper field URI
  - Default values for certain fields are automatically generated, including `Date created`, `Modified`, `Metadata Version`
  - Calculated values for certain fields are automatically generated based on other fields, including `Index Year`, `Centroid`, `Geometetry`
  - The values for certain fields are adjusted to match schema requirements. Affected fields include: `Bounding Box` (reorder coordinates), `Date Range` (change to Solr format), 
  - The key:value pairs for the References field are matched and grouped as a serialized JSON
  - The resulting JSON passes validation checks for the OGM Aardvark schema

## Tool Management

### 16. Add, edit, and remove fields
- **Requirement ID**: admin-16
- **Description**: Curators may need to update the metadata schema
- **Acceptance Criteria**:
   - Curator can add, edit, or remove any field from the database 

### 17. Update the record interface
- **Requirement ID**: admin-17
- **Description**: Curators may need to adjust the layout and content of the record editing view
- **Acceptance Criteria**:
   - Curator can add, edit, or remove any field from the form
   - Curator can rearrange the order of the fields
   - Curator can change the headings and groups of the fields 








	

## Functional Requirements: GBL Admin

### 1. User Login
- **Requirement ID**: admin-01
- **Description**: GBL Admin shall allow curators to securely log in to manage records.
- **Acceptance Criteria**:
  - Curators can log in using their institutional email.
  - Authentication must be handled via the *central Authentication Service.*
  - The system should log all login attempts.
- **Dependencies**: Relies on the *Authentication Service* for credential verification.

### 2. Dashboard View
- **Requirement ID**: admin-02
- **Description**: A dashboard that provides an overview of records and quick access to administrative tools.
- **Acceptance Criteria**:
  - Dashboard loads within 5 seconds upon login.
  - Displays a list of recent records and links to administrative tools.

### 3. Text Search
- **Requirement ID**: admin-03
- **Description**: Enable curators to perform a free text search across all metadata fields.
- **Acceptance Criteria**:
  - Returns relevant search results within 5 seconds.
  - Supports partial text input and common search operators.

### 4. Faceted Search
- **Requirement ID**: admin-04
- **Description**: Provide curators with faceted search capabilities to filter records efficiently.
- **Acceptance Criteria**:
  - Facets accurately reflect the counts of underlying data.
  - Users can apply multiple facets simultaneously.
- **Facets Include**:
  - Date Created, Publication State, Date Accessioned, Resource Class, Provider, Accrual Method, Public/Restricted, Member Of, Resource Type, Georeferenced.

### 5. Advanced Search
- **Requirement ID**: admin-05
- **Description**: An advanced search form that allows curators to perform complex queries.
- **Acceptance Criteria**:
  - Users can construct queries using multiple fields
  - The form supports dropdowns for field selection.
- **Fields Include**:
  - Resource Class, Provider, Date Accessioned, Code, Is Part Of, Member Of, Resource Type, Format, Suppressed, Child Record, Georeferenced.

### 6. Batch Record Import
- **Requirement ID**: admin-06
- **Description**: Curators can import records in bulk using a templated CSV format.
- **Acceptance Criteria**:
  - The system validates the format and content of the CSV file before import.
  - Provides a report on the success/failure of record imports.

### 7. Batch Record Export
- **Requirement ID**: admin-07
- **Description**: Enable curators to export records in a templated CSV format.
- **Acceptance Criteria**:
  - Exported CSV files must match the specified template format.
  - Curators can select which records to export based on search results or filters.




	
## Functional Requirements: BTAA Geoportal
	•	

# Requirements Document

## Introduction

The candidate bulk registration system currently has a critical data persistence issue. While the system successfully parses CSV files and generates IDs, the candidate data is not being properly stored in the database tables. This spec addresses the gap between the current implementation (which only creates invite records) and the required implementation (which should create complete user accounts with all associated data, similar to individual registration).

## Glossary

- **Bulk_Registration_System**: The system component responsible for processing CSV files containing multiple candidate records and creating user accounts in batch
- **Individual_Registration_System**: The existing system component that handles single candidate registration through the step-by-step UI flow
- **Candidate_Data**: All information about a candidate including personal info, employment history, education records, certifications, and identity documents
- **User_Account**: A complete user record in the users table with associated profile, roles, and authentication credentials
- **Invite_Record**: A record in org_candidate_invites table that tracks invitation status
- **Application_Record**: A record in candidate_applications table that tracks the candidate's registration progress
- **PII_Tables**: Database tables storing encrypted personally identifiable information (candidate_profile_pii, candidate_identities_pii)
- **Password_Hash**: Bcrypt-hashed password stored in the users table
- **Generated_Password**: A randomly generated secure password for bulk-registered candidates
- **PRORA_ID**: Unique identifier generated for each employee in the employee_global_identity table
- **Transaction**: A database operation that ensures all-or-nothing execution for data consistency

## Requirements

### Requirement 1: User Account Creation

**User Story:** As an HR manager, I want bulk-registered candidates to have complete user accounts created, so that they can log in and access the system immediately.

#### Acceptance Criteria

1. WHEN a valid candidate is processed from CSV, THE Bulk_Registration_System SHALL create a record in the users table with email, password_hash, status, and phone
2. WHEN a user account is created, THE Bulk_Registration_System SHALL generate a secure random password and store its bcrypt hash in the password_hash field
3. WHEN a user account is created, THE Bulk_Registration_System SHALL set the status field to 'ACTIVE'
4. WHEN a user account is created, THE Bulk_Registration_System SHALL create a corresponding record in user_profiles table with the user_id and full_name
5. WHEN a user account is created, THE Bulk_Registration_System SHALL create a record in user_roles table linking the user_id to the EMPLOYEE role_id

### Requirement 2: Application and Identity Creation

**User Story:** As a system administrator, I want bulk registrations to follow the same database flow as individual registrations, so that data integrity and consistency are maintained.

#### Acceptance Criteria

1. WHEN a candidate account is created, THE Bulk_Registration_System SHALL create a record in candidate_applications with source_type='ORG', status='SUBMITTED', and submitted_at timestamp
2. WHEN a candidate application is created, THE Bulk_Registration_System SHALL generate a PRORA_ID using the generateProraId function
3. WHEN a PRORA_ID is generated, THE Bulk_Registration_System SHALL create a record in employee_global_identity table with the user_id and prora_id
4. WHEN an employee_global_identity record is created, THE Bulk_Registration_System SHALL link it to the candidate_applications record via employee_global_id field
5. WHEN a candidate application is created, THE Bulk_Registration_System SHALL create a record in candidate_application_gate with has_account=TRUE

### Requirement 3: Personal Information Storage

**User Story:** As a compliance officer, I want candidate personal information to be encrypted and stored properly, so that we meet data protection requirements.

#### Acceptance Criteria

1. WHEN personal information is provided in CSV, THE Bulk_Registration_System SHALL encrypt all PII fields using the encryptPlain function
2. WHEN personal information is provided, THE Bulk_Registration_System SHALL store encrypted data in candidate_profile_pii table including first_name_enc, middle_name_enc, last_name_enc, dob_enc, gender_enc, mobile_enc, home_address_current_enc, and home_address_permanent_enc
3. WHEN identity documents are provided in CSV, THE Bulk_Registration_System SHALL store encrypted data in candidate_identities_pii table including pan_enc, aadhaar_enc, passport_enc, and uan_enc
4. WHEN date of birth is provided, THE Bulk_Registration_System SHALL format it using formatDateDDMMYYYY function before encryption
5. WHEN address fields are provided, THE Bulk_Registration_System SHALL combine them using combineAddress function before encryption

### Requirement 4: Employment History Storage

**User Story:** As a background verification officer, I want employment history from CSV to be stored in the database, so that I can verify candidate work experience.

#### Acceptance Criteria

1. WHEN employment information is provided in CSV, THE Bulk_Registration_System SHALL create a record in candidate_employers table with encrypted company_name_enc, employer_address_enc, hr_contact_email_enc, and employer_phone_enc
2. WHEN an employer record is created, THE Bulk_Registration_System SHALL link it to the application_id
3. WHEN designation information is provided, THE Bulk_Registration_System SHALL create a record in candidate_employer_designations table with encrypted designation_title_enc, from_date, to_date, is_current, and employee_number_enc
4. WHEN a designation record is created, THE Bulk_Registration_System SHALL link it to the employer_id
5. WHEN employment dates are provided in DD/MM/YYYY format, THE Bulk_Registration_System SHALL parse and convert them to ISO date format

### Requirement 5: Education Records Storage

**User Story:** As a verification specialist, I want education records from CSV to be stored in the database, so that I can verify candidate qualifications.

#### Acceptance Criteria

1. WHEN education information is provided in CSV, THE Bulk_Registration_System SHALL create a record in candidate_education_records table with qualification_level, order_index, and encrypted institute_name_enc
2. WHEN education dates are provided, THE Bulk_Registration_System SHALL store from_date and to_date in ISO format
3. WHEN roll number is provided, THE Bulk_Registration_System SHALL store it encrypted in roll_or_prn_enc field
4. WHEN percentage is provided, THE Bulk_Registration_System SHALL store it encrypted in percentage_enc field
5. WHEN multiple education records exist for a candidate, THE Bulk_Registration_System SHALL assign sequential order_index values starting from 1

### Requirement 6: Password Document Generation

**User Story:** As an HR manager, I want to receive a document containing all generated passwords, so that I can securely distribute login credentials to bulk-registered candidates.

#### Acceptance Criteria

1. WHEN bulk registration completes successfully, THE Bulk_Registration_System SHALL generate a CSV document containing candidate_email and generated_password for each successfully registered candidate
2. WHEN the password document is generated, THE Bulk_Registration_System SHALL include a timestamp in the filename
3. WHEN the password document is generated, THE Bulk_Registration_System SHALL return it as a downloadable file to the HR user
4. WHEN the password document is generated, THE Bulk_Registration_System SHALL include a warning header stating that passwords should be distributed securely and changed on first login
5. THE Bulk_Registration_System SHALL NOT store plain-text passwords in any database table

### Requirement 7: Transaction Integrity

**User Story:** As a database administrator, I want bulk registration to use database transactions, so that partial failures don't leave the database in an inconsistent state.

#### Acceptance Criteria

1. WHEN processing a single candidate, THE Bulk_Registration_System SHALL wrap all database operations in a transaction
2. IF any database operation fails for a candidate, THEN THE Bulk_Registration_System SHALL rollback all changes for that candidate
3. WHEN a candidate transaction fails, THE Bulk_Registration_System SHALL record the error in the bulk_registration_batch_items table with status='FAILED'
4. WHEN a candidate transaction succeeds, THE Bulk_Registration_System SHALL commit all changes and record status='SUCCESS' in bulk_registration_batch_items
5. WHEN processing multiple candidates, THE Bulk_Registration_System SHALL process each candidate in an independent transaction to prevent one failure from affecting others

### Requirement 8: Error Handling and Reporting

**User Story:** As an HR manager, I want detailed error reporting for failed registrations, so that I can correct issues and re-submit candidates.

#### Acceptance Criteria

1. WHEN a candidate registration fails, THE Bulk_Registration_System SHALL capture the specific error message
2. WHEN a candidate registration fails, THE Bulk_Registration_System SHALL include the row number from the CSV file in the error report
3. WHEN bulk registration completes, THE Bulk_Registration_System SHALL return a summary with total_processed, success_count, error_count, and a list of errors
4. WHEN duplicate email is detected, THE Bulk_Registration_System SHALL return a clear error message indicating the email already exists
5. WHEN a database constraint violation occurs, THE Bulk_Registration_System SHALL return a user-friendly error message instead of raw database error

### Requirement 9: Backward Compatibility

**User Story:** As a system maintainer, I want the bulk registration fix to maintain compatibility with existing invite-based flow, so that current functionality is not broken.

#### Acceptance Criteria

1. THE Bulk_Registration_System SHALL continue to create records in org_candidate_invites table for tracking purposes
2. THE Bulk_Registration_System SHALL continue to create records in bulk_registration_batches table for audit trail
3. THE Bulk_Registration_System SHALL continue to create records in bulk_registration_batch_items table for detailed tracking
4. WHEN a candidate is successfully registered, THE Bulk_Registration_System SHALL update the invite record status to 'COMPLETED'
5. THE Bulk_Registration_System SHALL maintain the existing API endpoints and response formats

### Requirement 10: Data Validation Enhancement

**User Story:** As a data quality manager, I want enhanced validation before database insertion, so that only valid data is stored.

#### Acceptance Criteria

1. WHEN email is provided, THE Bulk_Registration_System SHALL validate it is not already in the users table before creating account
2. WHEN phone number is provided, THE Bulk_Registration_System SHALL validate the format matches the expected pattern
3. WHEN PAN number is provided, THE Bulk_Registration_System SHALL validate it matches the pattern ABCDE1234F
4. WHEN Aadhaar number is provided, THE Bulk_Registration_System SHALL validate it is exactly 12 digits
5. WHEN dates are provided, THE Bulk_Registration_System SHALL validate they are in DD/MM/YYYY format and represent valid dates

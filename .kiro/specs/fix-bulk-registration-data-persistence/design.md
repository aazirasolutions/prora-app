# Design Document

## Overview

The bulk registration system currently only creates invite records without fully populating user accounts and associated database tables. This design addresses the data persistence gap by implementing a complete account creation flow that mirrors the individual registration process.

The fix involves modifying the `CandidateBulkRegistrationRepository.createBulkCandidateInvites` method to:
1. Create complete user accounts with hashed passwords
2. Generate PRORA IDs and employee global identities
3. Store encrypted personal information in PII tables
4. Store employment, education, and certification data
5. Generate a password document for HR distribution
6. Maintain transaction integrity for each candidate

## Architecture

### Current Flow (Broken)
```
CSV Upload → Parse → Validate → Create Invite Records → ❌ Missing: User Account Creation
```

### Fixed Flow
```
CSV Upload → Parse → Validate → 
  For Each Candidate (in transaction):
    1. Create User Account (users, user_profiles, user_roles)
    2. Generate PRORA ID (employee_global_identity)
    3. Create Application (candidate_applications, candidate_application_gate)
    4. Store Personal Info (candidate_profile_pii, candidate_identities_pii)
    5. Store Employment (candidate_employers, candidate_employer_designations)
    6. Store Education (candidate_education_records)
    7. Create Invite Record (org_candidate_invites)
    8. Record Batch Item (bulk_registration_batch_items)
  → Generate Password Document → Return Results
```

### Database Transaction Strategy

Each candidate will be processed in an independent transaction to ensure:
- One candidate's failure doesn't affect others
- Complete rollback on any error for a single candidate
- Atomic creation of all related records

## Components and Interfaces

### Modified Repository Method

**Method**: `CandidateBulkRegistrationRepository.createBulkCandidateInvites`

**New Parameters**:
- No changes to method signature
- Internal behavior changes to create full accounts

**New Return Fields**:
```typescript
interface BulkInviteResult {
  success: boolean;
  message: string;
  successCount: number;
  errorCount: number;
  inviteIds: string[];
  passwordDocument?: Buffer;  // NEW: CSV with emails and passwords
  errors?: string[];
}
```

### New Helper Methods

#### 1. `generateSecurePassword()`
```typescript
private generateSecurePassword(): string
```
- Generates a random 12-character password
- Includes uppercase, lowercase, numbers, and special characters
- Returns plain-text password (for document generation)

#### 2. `hashPassword(password: string)`
```typescript
private async hashPassword(password: string): Promise<string>
```
- Uses bcrypt to hash password with salt rounds = 10
- Returns hashed password for database storage

#### 3. `createUserAccount(candidate, passwordHash, client)`
```typescript
private async createUserAccount(
  candidate: ParsedCandidate,
  passwordHash: string,
  client: PoolClient
): Promise<string>
```
- Creates user in users table
- Creates user_profile record
- Creates user_roles record (EMPLOYEE role)
- Returns user_id

#### 4. `createApplicationWithProraId(userId, organizationId, hrUserId, inviteId, client)`
```typescript
private async createApplicationWithProraId(
  userId: string,
  organizationId: string,
  hrUserId: string,
  inviteId: string,
  client: PoolClient
): Promise<{ applicationId: string; candidateUid: string; proraId: string }>
```
- Generates PRORA ID using generateProraId()
- Creates employee_global_identity record
- Creates candidate_applications record with SUBMITTED status
- Creates candidate_application_gate record
- Returns applicationId, candidateUid, proraId

#### 5. `generatePasswordDocument(passwordRecords)`
```typescript
private generatePasswordDocument(
  passwordRecords: Array<{ email: string; password: string; name: string }>
): Buffer
```
- Creates CSV with headers: Email, Name, Password, Generated At
- Includes warning header about secure distribution
- Returns Buffer for download

### Integration with Existing Code

The fix will reuse existing utility functions:
- `encryptPlain()` from `utils/Candidatecrypto.ts` for PII encryption
- `generateProraId()` from `utils/CandidateidGenerator.ts` for PRORA ID generation
- `formatDateDDMMYYYY()` from `utils/Candidatecrypto.ts` for date formatting
- `combineAddress()` from `utils/Candidatecrypto.ts` for address formatting

The fix will follow the same patterns as `CandidateRegistration.repo.ts`:
- Transaction management
- Error handling
- Data encryption
- Table insertion order

## Data Models

### User Account Creation

**users table**:
```sql
INSERT INTO users (email, password_hash, status, phone, created_at, updated_at)
VALUES ($email, $passwordHash, 'ACTIVE', $phone, NOW(), NOW())
RETURNING user_id
```

**user_profiles table**:
```sql
INSERT INTO user_profiles (user_id, full_name, created_at, updated_at)
VALUES ($userId, $fullName, NOW(), NOW())
```

**user_roles table**:
```sql
INSERT INTO user_roles (user_id, role_id, created_at)
VALUES ($userId, (SELECT role_id FROM roles WHERE role_name = 'EMPLOYEE'), NOW())
```

### Application and Identity Creation

**employee_global_identity table**:
```sql
INSERT INTO employee_global_identity (user_id, prora_id, created_at)
VALUES ($userId, $proraId, NOW())
RETURNING employee_global_id
```

**candidate_applications table**:
```sql
INSERT INTO candidate_applications (
  status, source_type, organization_id, hr_user_id, invite_id,
  candidate_user_id, employee_global_id, submitted_at, created_at
)
VALUES (
  'SUBMITTED', 'ORG', $organizationId, $hrUserId, $inviteId,
  $userId, $employeeGlobalId, NOW(), NOW()
)
RETURNING application_id, candidate_uid
```

**candidate_application_gate table**:
```sql
INSERT INTO candidate_application_gate (
  application_id, has_account, has_electronic_consent, can_fill_form, created_at
)
VALUES ($applicationId, TRUE, FALSE, FALSE, NOW())
```

### Personal Information Storage

**candidate_profile_pii table**:
```sql
INSERT INTO candidate_profile_pii (
  application_id, first_name_enc, middle_name_enc, last_name_enc,
  dob_enc, gender_enc, mobile_enc, home_address_current_enc,
  home_address_permanent_enc, created_at
)
VALUES (
  $applicationId, $firstNameEnc, $middleNameEnc, $lastNameEnc,
  $dobEnc, $genderEnc, $mobileEnc, $currentAddressEnc,
  $permanentAddressEnc, NOW()
)
```

**candidate_identities_pii table**:
```sql
INSERT INTO candidate_identities_pii (
  application_id, pan_enc, aadhaar_enc, passport_enc, uan_enc, created_at
)
VALUES (
  $applicationId, $panEnc, $aadhaarEnc, $passportEnc, $uanEnc, NOW()
)
```

### Employment Data Storage

**candidate_employers table**:
```sql
INSERT INTO candidate_employers (
  application_id, company_name_enc, employer_address_enc,
  hr_contact_email_enc, employer_phone_enc, can_contact_employer, created_at
)
VALUES (
  $applicationId, $companyNameEnc, $employerAddressEnc,
  $hrContactEmailEnc, $employerPhoneEnc, FALSE, NOW()
)
RETURNING employer_id
```

**candidate_employer_designations table**:
```sql
INSERT INTO candidate_employer_designations (
  employer_id, designation_title_enc, from_date, to_date,
  is_current, employee_number_enc, created_at
)
VALUES (
  $employerId, $designationEnc, $fromDate, $toDate,
  $isCurrent, $employeeNumberEnc, NOW()
)
```

### Education Data Storage

**candidate_education_records table**:
```sql
INSERT INTO candidate_education_records (
  application_id, qualification_level, order_index, institute_name_enc,
  from_date, to_date, roll_or_prn_enc, percentage_enc, created_at
)
VALUES (
  $applicationId, $qualificationLevel, $orderIndex, $instituteNameEnc,
  $fromDate, $toDate, $rollNumberEnc, $percentageEnc, NOW()
)
```

### Invite and Batch Tracking

**org_candidate_invites table** (existing, now updated):
```sql
-- After successful account creation, update invite status
UPDATE org_candidate_invites
SET status = 'COMPLETED', completed_at = NOW()
WHERE invite_id = $inviteId
```

**bulk_registration_batch_items table** (existing):
```sql
INSERT INTO bulk_registration_batch_items (
  batch_id, invite_id, candidate_email, candidate_name,
  row_number, status, error_message, created_at
)
VALUES (
  $batchId, $inviteId, $email, $name,
  $rowNumber, $status, $errorMessage, NOW()
)
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Complete User Account Creation
*For any* valid candidate processed from CSV, the system should create a complete user account including: a users table record with email, bcrypt-hashed password, status='ACTIVE', and phone; a user_profiles record with user_id and full_name; and a user_roles record linking to the EMPLOYEE role.
**Validates: Requirements 1.1, 1.2, 1.3, 1.4, 1.5**

### Property 2: Complete Application and Identity Creation
*For any* created candidate account, the system should create a complete application including: a candidate_applications record with source_type='ORG', status='SUBMITTED', and submitted_at timestamp; an employee_global_identity record with generated PRORA_ID; proper linkage via employee_global_id field; and a candidate_application_gate record with has_account=TRUE.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

### Property 3: Encrypted PII Storage
*For any* candidate with personal information provided in CSV, all PII fields should be encrypted using encryptPlain and stored in the appropriate tables (candidate_profile_pii and candidate_identities_pii), with no plain-text values in the database.
**Validates: Requirements 3.1, 3.2, 3.3**

### Property 4: Date and Address Formatting
*For any* candidate with date of birth or address fields, the system should format dates using formatDateDDMMYYYY and combine address components using combineAddress before encryption and storage.
**Validates: Requirements 3.4, 3.5**

### Property 5: Complete Employment Data Storage
*For any* candidate with employment information, the system should create encrypted employer records in candidate_employers linked to the application_id, and designation records in candidate_employer_designations linked to the employer_id, with dates converted to ISO format.
**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**

### Property 6: Complete Education Data Storage
*For any* candidate with education information, the system should create records in candidate_education_records with encrypted fields, dates in ISO format, and sequential order_index values starting from 1 for multiple records.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

### Property 7: Password Document Generation
*For any* successful bulk registration, the system should generate a CSV document containing email and password for each successfully registered candidate, returned as a downloadable Buffer, with no plain-text passwords stored in the database.
**Validates: Requirements 6.1, 6.3, 6.5**

### Property 8: Transaction Atomicity
*For any* candidate being processed, either all database records (users, user_profiles, user_roles, candidate_applications, employee_global_identity, candidate_application_gate, PII tables, employment, education, invite) should be created successfully, or none should exist if any operation fails.
**Validates: Requirements 7.1, 7.2**

### Property 9: Batch Item Recording
*For any* processed candidate, a record should exist in bulk_registration_batch_items with status='SUCCESS' if all operations succeeded, or status='FAILED' with an error message if any operation failed.
**Validates: Requirements 7.3, 7.4**

### Property 10: Transaction Isolation
*For any* batch of multiple candidates, the failure of one candidate's transaction should not prevent other candidates from being processed successfully.
**Validates: Requirements 7.5**

### Property 11: Error Reporting Completeness
*For any* bulk registration operation, the return value should include total_processed, success_count, error_count, and a list of errors with row numbers for failed candidates.
**Validates: Requirements 8.1, 8.2, 8.3**

### Property 12: User-Friendly Error Messages
*For any* database constraint violation or error, the system should return a user-friendly error message rather than raw database error text.
**Validates: Requirements 8.5**

### Property 13: Backward Compatibility
*For any* successfully registered candidate, the system should create records in org_candidate_invites (with status='COMPLETED'), bulk_registration_batches, and bulk_registration_batch_items tables for tracking and audit purposes.
**Validates: Requirements 9.1, 9.2, 9.3, 9.4**

### Property 14: Pre-Creation Validation
*For any* candidate email, the system should validate it doesn't already exist in the users table before attempting account creation, and should validate phone, PAN, Aadhaar, and date formats match expected patterns.
**Validates: Requirements 10.1, 10.2, 10.3, 10.4, 10.5**

## Error Handling

### Error Categories

1. **Validation Errors** (Pre-processing)
   - Invalid email format
   - Duplicate email in batch or database
   - Invalid phone number format
   - Invalid PAN/Aadhaar format
   - Invalid date format
   - Missing required fields

2. **Database Errors** (During processing)
   - Constraint violations
   - Foreign key violations
   - Connection errors
   - Transaction deadlocks

3. **System Errors** (Infrastructure)
   - Password generation failures
   - Encryption failures
   - PRORA ID generation failures

### Error Handling Strategy

**Validation Phase**:
- Validate all candidates before starting database operations
- Return early with validation errors if any candidate is invalid
- Provide row numbers for all validation errors

**Processing Phase**:
- Wrap each candidate in an independent transaction
- Catch and log all errors with full context
- Record failures in bulk_registration_batch_items
- Continue processing remaining candidates
- Transform database errors into user-friendly messages

**Error Message Transformation**:
```typescript
// Example transformations
"duplicate key value violates unique constraint" 
  → "Email already exists in the system"

"foreign key constraint violation"
  → "Invalid reference data - please contact support"

"connection timeout"
  → "Database connection issue - please try again"
```

### Rollback Strategy

Each candidate transaction includes:
1. BEGIN transaction
2. Create all records
3. If any error: ROLLBACK (removes all records for this candidate)
4. If success: COMMIT (persists all records for this candidate)
5. Record result in batch_items table

## Testing Strategy

### Dual Testing Approach

The implementation will use both unit tests and property-based tests to ensure comprehensive coverage:

**Unit Tests** - Focus on specific examples and edge cases:
- Test single candidate with complete data
- Test single candidate with minimal data
- Test duplicate email detection
- Test invalid data format handling
- Test database constraint violations
- Test transaction rollback on error
- Test password document generation format
- Test error message transformations

**Property-Based Tests** - Verify universal properties across all inputs:
- Use a property-based testing library (e.g., fast-check for TypeScript)
- Configure each test to run minimum 100 iterations
- Generate random candidate data with various combinations of fields
- Verify all 14 correctness properties hold for generated data
- Test with edge cases: empty optional fields, maximum length strings, boundary dates

### Property Test Configuration

Each property test will:
- Run 100+ iterations with randomized inputs
- Include a comment tag referencing the design property
- Tag format: `// Feature: fix-bulk-registration-data-persistence, Property N: [property text]`
- Use database transactions that rollback after each test
- Verify database state matches expected outcomes

### Test Data Generation

Property tests will generate:
- Random valid emails (unique within batch)
- Random names (various lengths and character sets)
- Random phone numbers (valid formats)
- Random PAN numbers (valid format: ABCDE1234F)
- Random Aadhaar numbers (12 digits)
- Random dates (valid DD/MM/YYYY format)
- Random addresses (various components)
- Random employment histories (0-5 employers)
- Random education records (0-5 records)
- Mix of complete and partial data

### Integration Testing

Integration tests will verify:
- End-to-end flow from CSV upload to password document generation
- API endpoint compatibility with existing frontend
- Database state consistency after bulk operations
- Performance with large batches (100+ candidates)
- Concurrent bulk registration operations

### Test Database Setup

Tests will use:
- Isolated test database with same schema as production
- Transaction-based cleanup (rollback after each test)
- Seeded reference data (roles, etc.)
- Mock S3 client for document storage tests

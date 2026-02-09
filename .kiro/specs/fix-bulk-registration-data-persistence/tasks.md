# Implementation Plan: Fix Bulk Registration Data Persistence

## Overview

This implementation plan addresses the critical data persistence issue in the candidate bulk registration system. The tasks are organized to incrementally build the complete account creation flow, starting with core infrastructure, then adding data storage layers, and finally integrating everything with proper error handling and testing.

## Tasks

- [x] 1. Add password generation and hashing utilities
  - Create `generateSecurePassword()` method in CandidateBulkRegistration.repo.ts
  - Create `hashPassword()` method using bcrypt with salt rounds = 10
  - Add bcrypt import and type definitions
  - _Requirements: 1.2, 6.5_

- [ ] 2. Implement user account creation method
  - [x] 2.1 Create `createUserAccount()` private method in repository
    - Accept candidate data and password hash as parameters
    - Insert record into users table with email, password_hash, status='ACTIVE', phone
    - Insert record into user_profiles table with user_id and full_name
    - Query roles table for EMPLOYEE role_id
    - Insert record into user_roles table linking user_id to EMPLOYEE role
    - Return user_id
    - _Requirements: 1.1, 1.3, 1.4, 1.5_
  
  - [ ] 2.2 Write property test for user account creation
    - **Property 1: Complete User Account Creation**
    - **Validates: Requirements 1.1, 1.2, 1.3, 1.4, 1.5**
    - Generate random candidate data
    - Call createUserAccount with test data
    - Verify users, user_profiles, and user_roles records exist
    - Verify password_hash is valid bcrypt format
    - Verify status is 'ACTIVE'
    - Verify role is 'EMPLOYEE'

- [ ] 3. Implement application and PRORA ID creation method
  - [x] 3.1 Create `createApplicationWithProraId()` private method
    - Import generateProraId from utils/CandidateidGenerator
    - Generate PRORA ID using generateProraId(client)
    - Insert record into employee_global_identity with user_id and prora_id
    - Insert record into candidate_applications with status='SUBMITTED', source_type='ORG', employee_global_id, submitted_at=NOW()
    - Insert record into candidate_application_gate with has_account=TRUE
    - Return applicationId, candidateUid, proraId
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_
  
  - [ ] 3.2 Write property test for application creation
    - **Property 2: Complete Application and Identity Creation**
    - **Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**
    - Create test user account
    - Call createApplicationWithProraId
    - Verify employee_global_identity record exists with PRORA ID
    - Verify candidate_applications record has correct status and source_type
    - Verify candidate_application_gate record has has_account=TRUE
    - Verify foreign key relationships are correct

- [ ] 4. Enhance personal information storage methods
  - [x] 4.1 Update `storePersonalInfo()` method to use encryptPlain
    - Import encryptPlain, formatDateDDMMYYYY, combineAddress from utils/Candidatecrypto
    - Encrypt all PII fields before insertion
    - Format DOB using formatDateDDMMYYYY if provided
    - Combine address components using combineAddress if provided
    - Insert into candidate_profile_pii with all encrypted fields
    - Insert into candidate_identities_pii with encrypted PAN, Aadhaar, Passport, UAN
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_
  
  - [ ] 4.2 Write property test for PII encryption
    - **Property 3: Encrypted PII Storage**
    - **Validates: Requirements 3.1, 3.2, 3.3**
    - Generate random personal information
    - Store using storePersonalInfo
    - Query database and verify stored values are encrypted (not equal to plain text)
    - Verify all required fields are populated
  
  - [ ] 4.3 Write property test for date and address formatting
    - **Property 4: Date and Address Formatting**
    - **Validates: Requirements 3.4, 3.5**
    - Generate random dates and addresses
    - Store using storePersonalInfo
    - Verify dates are formatted correctly
    - Verify addresses are combined correctly

- [ ] 5. Enhance employment information storage methods
  - [x] 5.1 Update `storeEmploymentInfo()` method
    - Encrypt company name, address, HR email, phone using encryptPlain
    - Parse employment dates from DD/MM/YYYY to ISO format using parseDate
    - Insert into candidate_employers with encrypted fields
    - Insert into candidate_employer_designations with encrypted designation, employee number
    - Set is_current based on presence of to_date
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_
  
  - [ ] 5.2 Write property test for employment data storage
    - **Property 5: Complete Employment Data Storage**
    - **Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**
    - Generate random employment data
    - Store using storeEmploymentInfo
    - Verify employer records exist with encrypted fields
    - Verify designation records exist and are linked correctly
    - Verify dates are in ISO format

- [ ] 6. Enhance education information storage methods
  - [x] 6.1 Update `storeEducationInfo()` method
    - Encrypt institute name, roll number, percentage using encryptPlain
    - Parse education dates from DD/MM/YYYY to ISO format
    - Assign sequential order_index starting from 1
    - Insert into candidate_education_records with all fields
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_
  
  - [ ] 6.2 Write property test for education data storage
    - **Property 6: Complete Education Data Storage**
    - **Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**
    - Generate random education records (including multiple records)
    - Store using storeEducationInfo
    - Verify records exist with encrypted fields
    - Verify dates are in ISO format
    - Verify order_index is sequential starting from 1

- [ ] 7. Checkpoint - Ensure all helper methods are working
  - Run all property tests for helper methods
  - Verify database state is correct after each operation
  - Ensure all tests pass, ask the user if questions arise

- [ ] 8. Implement password document generation
  - [x] 8.1 Create `generatePasswordDocument()` private method
    - Accept array of { email, password, name } objects
    - Create CSV with headers: Email, Name, Password, Generated At
    - Add warning header: "SECURITY WARNING: Distribute these passwords securely. Candidates should change passwords on first login."
    - Include timestamp in each row
    - Return Buffer for download
    - _Requirements: 6.1, 6.2, 6.3, 6.4_
  
  - [ ] 8.2 Write unit test for password document format
    - Generate test password records
    - Call generatePasswordDocument
    - Verify CSV format is correct
    - Verify warning header is present
    - Verify all records are included

- [x] 9. Refactor main createBulkCandidateInvites method
  - [x] 9.1 Add password tracking array at method start
    - Create array to store { email, password, name } for each successful registration
    - Initialize before candidate processing loop
    - _Requirements: 6.1_
  
  - [x] 9.2 Restructure candidate processing loop
    - Move invite creation to happen AFTER user account creation
    - Generate password before creating user account
    - Store password in tracking array after successful account creation
    - Update invite status to 'COMPLETED' after successful registration
    - _Requirements: 1.1, 9.4_
  
  - [x] 9.3 Add user account creation to processing loop
    - Generate secure password using generateSecurePassword()
    - Hash password using hashPassword()
    - Call createUserAccount() with candidate data and password hash
    - Store returned user_id for subsequent operations
    - Wrap in try-catch for error handling
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_
  
  - [x] 9.4 Add application creation to processing loop
    - Call createApplicationWithProraId() with user_id and other parameters
    - Store returned applicationId, candidateUid, proraId
    - Use applicationId for subsequent data storage operations
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_
  
  - [x] 9.5 Add conditional data storage calls
    - Check hasPersonalInfo() and call storePersonalInfo() if true
    - Check hasEmploymentInfo() and call storeEmploymentInfo() if true
    - Check hasEducationInfo() and call storeEducationInfo() if true
    - All calls should use the applicationId from step 9.4
    - _Requirements: 3.1, 3.2, 3.3, 4.1, 5.1_
  
  - [x] 9.6 Add password to tracking array after success
    - After all operations succeed for a candidate, add { email, password, name } to tracking array
    - Only add if transaction commits successfully
    - _Requirements: 6.1_

- [ ] 10. Enhance error handling and validation
  - [ ] 10.1 Add pre-creation email validation
    - Before creating user account, query users table for existing email
    - If email exists, throw error with message "Email already exists in the system"
    - Add to existing email validation in the loop
    - _Requirements: 10.1_
  
  - [ ] 10.2 Add enhanced format validation
    - Validate phone number format using existing isValidPhone method
    - Add PAN validation: regex /^[A-Z]{5}[0-9]{4}[A-Z]$/
    - Add Aadhaar validation: regex /^[0-9]{12}$/
    - Add date validation: check DD/MM/YYYY format and valid date
    - Return validation errors before processing
    - _Requirements: 10.2, 10.3, 10.4, 10.5_
  
  - [ ] 10.3 Add database error transformation
    - Wrap database operations in try-catch
    - Transform "duplicate key" errors to "Email already exists"
    - Transform "foreign key" errors to "Invalid reference data"
    - Transform "connection" errors to "Database connection issue"
    - Include row number in all error messages
    - _Requirements: 8.1, 8.2, 8.5_
  
  - [ ] 10.4 Write property test for error handling
    - **Property 11: Error Reporting Completeness**
    - **Validates: Requirements 8.1, 8.2, 8.3**
    - Generate batch with some invalid candidates
    - Process batch
    - Verify return includes total_processed, success_count, error_count
    - Verify errors array includes row numbers
  
  - [ ] 10.5 Write unit test for duplicate email error
    - Create user with test email
    - Try to register candidate with same email
    - Verify error message mentions "already exists"
    - **Validates: Requirements 8.4**

- [ ] 11. Add transaction management
  - [ ] 11.1 Wrap each candidate in independent transaction
    - Add BEGIN at start of candidate processing
    - Add COMMIT after all operations succeed
    - Add ROLLBACK in catch block if any operation fails
    - Ensure transaction isolation between candidates
    - _Requirements: 7.1, 7.2, 7.5_
  
  - [ ] 11.2 Update batch item recording
    - Record status='SUCCESS' in bulk_registration_batch_items after COMMIT
    - Record status='FAILED' with error_message in catch block
    - Ensure batch item is recorded even if transaction fails
    - _Requirements: 7.3, 7.4_
  
  - [ ] 11.3 Write property test for transaction atomicity
    - **Property 8: Transaction Atomicity**
    - **Validates: Requirements 7.1, 7.2**
    - Simulate failure during candidate processing
    - Verify no partial records exist in database
    - Verify either all records exist or none exist
  
  - [ ] 11.4 Write property test for transaction isolation
    - **Property 10: Transaction Isolation**
    - **Validates: Requirements 7.5**
    - Process batch with one invalid candidate
    - Verify other candidates are processed successfully
    - Verify invalid candidate has no database records

- [ ] 12. Add password document to return value
  - [ ] 12.1 Generate password document after processing loop
    - Call generatePasswordDocument() with password tracking array
    - Only generate if successCount > 0
    - Store in passwordDocument variable
    - _Requirements: 6.1, 6.3_
  
  - [ ] 12.2 Update return value to include password document
    - Add passwordDocument field to BulkInviteResult interface
    - Return passwordDocument in success case
    - Update controller to handle password document in response
    - _Requirements: 6.1, 6.3_
  
  - [ ] 12.3 Write property test for password document generation
    - **Property 7: Password Document Generation**
    - **Validates: Requirements 6.1, 6.3, 6.5**
    - Process successful bulk registration
    - Verify passwordDocument is returned as Buffer
    - Verify it contains all registered emails
    - Verify no plain-text passwords in database

- [ ] 13. Update backward compatibility tracking
  - [ ] 13.1 Ensure invite records are still created
    - Verify org_candidate_invites insert still happens
    - Update invite status to 'COMPLETED' after successful registration
    - Keep existing invite token generation
    - _Requirements: 9.1, 9.4_
  
  - [ ] 13.2 Ensure batch tracking records are created
    - Verify bulk_registration_batches record is created
    - Verify bulk_registration_batch_items records are created
    - Update batch with success/failure counts
    - _Requirements: 9.2, 9.3_
  
  - [ ] 13.3 Write property test for backward compatibility
    - **Property 13: Backward Compatibility**
    - **Validates: Requirements 9.1, 9.2, 9.3, 9.4**
    - Process bulk registration
    - Verify invite records exist with status='COMPLETED'
    - Verify batch records exist
    - Verify batch item records exist

- [ ] 14. Checkpoint - Integration testing
  - Test complete flow with sample CSV file
  - Verify all database tables are populated correctly
  - Verify password document is generated
  - Verify error handling works for invalid data
  - Ensure all tests pass, ask the user if questions arise

- [ ] 15. Update controller to handle password document
  - [x] 15.1 Modify submitBulkCandidates response
    - Check if result includes passwordDocument
    - If present, set appropriate headers for CSV download
    - Return password document as attachment
    - Include success message with download instructions
    - _Requirements: 6.3_
  
  - [ ] 15.2 Add endpoint documentation
    - Update API comments to mention password document
    - Document new response format
    - Add security warnings about password distribution

- [ ] 16. Add comprehensive validation property tests
  - [ ] 16.1 Write property test for pre-creation validation
    - **Property 14: Pre-Creation Validation**
    - **Validates: Requirements 10.1, 10.2, 10.3, 10.4, 10.5**
    - Generate candidates with various invalid data
    - Verify duplicate emails are rejected
    - Verify invalid phone/PAN/Aadhaar/dates are rejected
    - Verify validation happens before database operations

- [ ] 17. Final integration and cleanup
  - [ ] 17.1 Add logging for debugging
    - Log each major step in candidate processing
    - Log transaction begin/commit/rollback
    - Log password document generation
    - Use consistent log format with candidate email
  
  - [ ] 17.2 Review and optimize database queries
    - Ensure proper indexing is used
    - Minimize number of queries per candidate
    - Use prepared statements where possible
  
  - [ ] 17.3 Add code comments and documentation
    - Document each new method with JSDoc
    - Add inline comments for complex logic
    - Update README.md with new functionality
    - Document password document format

- [ ] 18. Final checkpoint - Complete system test
  - Run full test suite (unit + property tests)
  - Test with large CSV file (100+ candidates)
  - Test with various data combinations
  - Test error scenarios
  - Verify performance is acceptable
  - Ensure all tests pass, ask the user if questions arise

## Notes

- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties
- Unit tests validate specific examples and edge cases
- Transaction management ensures data consistency
- Password document provides secure credential distribution

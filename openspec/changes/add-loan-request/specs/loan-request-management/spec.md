# Spec Delta

## MODIFIED Requirements

### Requirement: Register incoming loan requests
The museum SHALL be able to register a loan request received from a museum, foundation, or public institution.

#### Scenario: Register a museum loan request
- **WHEN** a loan request is received from another museum
- **THEN** the museum can register it in the loan request process

#### Scenario: Register a foundation loan request
- **WHEN** a loan request is received from a foundation
- **THEN** the museum can register it in the loan request process

#### Scenario: Register a public-institution loan request
- **WHEN** a loan request is received from a public institution
- **THEN** the museum can register it in the loan request process

#### Scenario: Reject an ineligible institution
- **WHEN** a loan request is received from an institution that is neither a museum, foundation, nor public institution
- **THEN** the museum does not register the loan request

## ADDED Requirements

### Requirement: Restrict loanable artwork types
A loan request SHALL contain only paintings, sculptures, drawings, or installations.

#### Scenario: Accept an eligible artwork type
- **WHEN** a loan request names an artwork that is a painting, sculpture, drawing, or installation
- **THEN** the artwork satisfies the loan eligibility rules

#### Scenario: Reject an ineligible artwork type
- **WHEN** a loan request names an artwork outside the painting, sculpture, drawing, and installation types
- **THEN** the artwork does not satisfy the loan eligibility rules

### Requirement: Require advance notice for loan requests
A loan request SHALL reach the registrar at least 30 calendar days before the exhibition opening date.

#### Scenario: Request arrives exactly 30 days before opening
- **WHEN** a loan request reaches the registrar exactly 30 calendar days before the exhibition opening date
- **THEN** the request satisfies the advance-notice requirement

#### Scenario: Request arrives more than 30 days before opening
- **WHEN** a loan request reaches the registrar more than 30 calendar days before the exhibition opening date
- **THEN** the request satisfies the advance-notice requirement

#### Scenario: Request arrives fewer than 30 days before opening
- **WHEN** a loan request reaches the registrar fewer than 30 calendar days before the exhibition opening date
- **THEN** the request does not satisfy the advance-notice requirement

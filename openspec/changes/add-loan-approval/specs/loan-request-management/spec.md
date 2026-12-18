# Spec Delta

## MODIFIED Requirements

### Requirement: Head of registrar approves every loan
Every loan SHALL be approved by the head of the registrar's office.

#### Scenario: Loan approval is assigned to the head
- **WHEN** a loan is approved
- **THEN** the approval is given by the head of the registrar's office

#### Scenario: Loan lacks registrar-head approval
- **WHEN** a loan has not been approved by the head of the registrar's office
- **THEN** the loan is not approved

### Requirement: Maximum loan duration
A loan SHALL last six months at most.

#### Scenario: Loan duration is within the limit
- **WHEN** a loan is established with a duration of six months or less
- **THEN** the duration satisfies the maximum loan duration

#### Scenario: Loan duration exceeds the limit
- **WHEN** a proposed loan duration exceeds six months
- **THEN** the duration does not satisfy the maximum loan duration

## ADDED Requirements

### Requirement: Director approval for high-value works
A loan SHALL require approval from the director when the artwork is worth more than 100000 euros.

#### Scenario: Artwork is worth exactly 100000 euros
- **WHEN** a loan is for an artwork worth exactly 100000 euros
- **THEN** director approval is not required

#### Scenario: Artwork is worth more than 100000 euros
- **WHEN** a loan is for an artwork worth more than 100000 euros
- **THEN** the loan requires the director's approval

#### Scenario: High-value work lacks director approval
- **WHEN** a loan is for an artwork worth more than 100000 euros and the director has not approved it
- **THEN** the loan is not approved

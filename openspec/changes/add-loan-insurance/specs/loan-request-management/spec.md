# Spec Delta

## MODIFIED Requirements

### Requirement: Arrange approved loan insurance
The museum SHALL arrange insurance for an approved artwork loan when the work is worth at least 10000 euros.

#### Scenario: Insurance is arranged for an approved loan
- **WHEN** an artwork loan has been approved
- **AND** the artwork is worth at least 10000 euros
- **THEN** the museum can arrange insurance for the loan

#### Scenario: Low-value work is exempt
- **WHEN** an approved artwork loan is for a work worth less than 10000 euros
- **THEN** the work can travel without insurance

#### Scenario: Insurance begins when work leaves gallery
- **WHEN** a work requiring insurance leaves the museum gallery
- **THEN** insurance coverage starts at that departure

#### Scenario: Insurance ends when work returns to wall
- **WHEN** a work requiring insurance is returned to its wall in the museum gallery
- **THEN** insurance coverage ends after the work is back on its wall

#### Scenario: Coverage remains active throughout the loan
- **WHEN** a work requiring insurance is away from the museum gallery
- **THEN** insurance coverage remains active until its return to the wall

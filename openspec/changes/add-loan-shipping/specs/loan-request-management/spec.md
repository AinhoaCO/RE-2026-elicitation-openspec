# Spec Delta

## ADDED Requirements

### Requirement: Approved fine-art carrier selection
The museum SHALL choose the carrier for an artwork loan from its approved list of fine-art carriers.

#### Scenario: Carrier is on the approved list
- **WHEN** the museum selects a fine-art carrier that appears on the approved list
- **THEN** the carrier selection satisfies the shipping requirement

#### Scenario: Carrier is not on the approved list
- **WHEN** the museum selects a fine-art carrier that does not appear on the approved list
- **THEN** the carrier selection does not satisfy the shipping requirement

### Requirement: Custom crates for high-value works
A work worth more than 200000 euros SHALL travel in a custom crate.

#### Scenario: Work is worth exactly 200000 euros
- **WHEN** a work worth exactly 200000 euros is prepared for transport
- **THEN** custom-crate travel is not required by the high-value threshold

#### Scenario: Work is worth more than 200000 euros
- **WHEN** a work worth more than 200000 euros is prepared for transport
- **THEN** the work must travel in a custom crate

### Requirement: Climate control for high-value works
A work worth more than 200000 euros SHALL travel with climate control.

#### Scenario: High-value work has climate control
- **WHEN** a work worth more than 200000 euros travels with climate control
- **THEN** the transport satisfies the climate-control requirement

#### Scenario: High-value work lacks climate control
- **WHEN** a work worth more than 200000 euros travels without climate control
- **THEN** the transport does not satisfy the climate-control requirement

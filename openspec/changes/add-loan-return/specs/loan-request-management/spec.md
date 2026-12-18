# Spec Delta

## ADDED Requirements

### Requirement: Return condition comparison
On return, the conservator SHALL compare the work with the condition report made before it left.

#### Scenario: Returned work matches its condition report
- **WHEN** the conservator finds no differences between the returned work and its pre-loan condition report
- **THEN** the work passes its return condition comparison

#### Scenario: Returned work differs from its condition report
- **WHEN** the conservator identifies a difference between the returned work and its pre-loan condition report
- **THEN** the work does not pass the return condition comparison without incident handling

### Requirement: Damage reporting deadline
The borrower SHALL report any damage within 24 hours of discovering it.

#### Scenario: Damage reported within 24 hours
- **WHEN** the borrower reports damage no later than 24 hours after discovery
- **THEN** the damage report is timely

#### Scenario: Damage reported after 24 hours
- **WHEN** the borrower reports damage more than 24 hours after discovery
- **THEN** the damage report is late

### Requirement: Borrower-funded damage restoration
Damage SHALL be restored by whoever the borrower chooses, with payment made by the borrower's insurer.

#### Scenario: Restoration provider is selected by the borrower
- **WHEN** the borrower selects a restoration provider
- **THEN** that provider can perform the damage restoration

#### Scenario: Insurer pays restoration
- **WHEN** a selected restoration provider completes approved damage restoration
- **THEN** the restoration cost is paid by the borrower's insurer

### Requirement: Equivalent replacement for lost works
A lost work SHALL be replaced with an equivalent work.

#### Scenario: Equivalent work replaces a lost work
- **WHEN** a borrowed work is lost and an equivalent work is available
- **THEN** the lost work is replaced by the equivalent work

### Requirement: Late-return charge
A late return SHALL be charged 100 euros per day.

#### Scenario: One day late
- **WHEN** a work is returned one day after the agreed return date
- **THEN** the borrower is charged 100 euros

#### Scenario: Three days late
- **WHEN** a work is returned three days after the agreed return date
- **THEN** the borrower is charged 300 euros

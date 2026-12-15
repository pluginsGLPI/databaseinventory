# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

### Fixed

- Improve performance of the Static groups, Contact logs and Computer groups tabs (paginated, loaded in a few queries)
- Evaluate each dynamic group only once when an agent requests its database inventory parameters
- Show an error when a database inventory request fails, and send each credential type only once
- Do not lock the user session while waiting for the agent answer

## [1.2.1] - 2026-12-04

### Added

- Add Transifex translations link to README

### Changed

- Make the plugin compatible with the Content Security Policy

## [1.2.0] - 2026-10-05

### Added

- GLPI 12 compatibility
- Enable `sudo` mode for `Credential` and `DatabaseParam`

### Fixed

- CI: fix Psalm cache directory, drop the stray `glpi-project/tools` composer dependency, declare a unique composer autoloader suffix

## [1.1.4] - 2026-08-03

### Fixed

- Decode dynamic group search filter as an array instead of an object
- Fix missing validation checks in database inventory tasks and actions

## [1.1.3] - 2026-05-05

### Fixed

- Fix bad SQL Query `Unknown column 'itemtype' in 'WHERE' `

## [1.1.2] - 2025-11-25

### Fixed

- Migrate dynamic group search from serialized to JSON format
- Fix dynamic group submit button

## [1.0.5] - 2025-11-25

### Fixed

- Migrate dynamic group search from serialized to JSON format
- Fix `Undefined array key "id"` when computer not already linkedo agent

## [1.1.1] - 2025-11-13

### Fixed

- Do not create sessions on CRON context

## [1.1.0] - 2025-09-29

### Added

- GLPI 11 compatibility


### Fixed

- Fix `Undefined array key "id"` when computer not already linkedo agent

## [1.0.4] - 2025-09-04

### Fixed

- Fix foreign key constraint in SQL query.
- Fix `Undefined array key "glpiname"` during database inventory task.
- Fix SQL error when add computer to static group .

## [1.0.3] - 2025-07-10

### Fixed

- Do not disclose `password` from `form` input.
- Improved access control checks when requesting database inventory.

## [1.0.2] - 2024-12-13

### Fixed

- Fix `displayTabContentForItem` for `PluginDatabaseinventoryContactLog`
- Fix foreign key constraint in `where` clause.

## [1.0.1] - 2024-12-11

### Fixed

- Fix foreign key constraint in SQL query.

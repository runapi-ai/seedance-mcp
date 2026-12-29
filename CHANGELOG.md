# Changelog

## [v0.5.0](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.5.0) - 2026-12-29

### Added
- Support Seedance 2.6, Seedance 2.6 Flash, Seedance 2.5 omni_reference_task_type, and the Seedance 2.5 draft creation and final render workflow.


## [v0.4.1](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.4.1) - 2026-12-17

### Removed
- Remove the retired enable_safety_checker option from the embedded MCP contract.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [v0.4.0](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.4.0) - 2026-11-30

### Added
- Support Seedance 2.5 Flash with frame and audio-only references and explicit reference task types.
- Expose 4k output resolution for Seedance 2.5, with H.265 (HEVC) 10-bit output.

### Changed
- Use the shared Zod 4 schema builder from MCP core and remove the unused direct Zod dependency from this model server manifest. MCP core requires Zod 4.6.6 or newer. Zod 3.x has no patch for GHSA-mrhx-c7xc-m3w5.
- Withhold unconfirmed adaptive-duration values while preserving previously public versions.


## [v0.3.2](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.3.2) - 2026-10-22

### Fixed
- Upgrade @modelcontextprotocol/sdk to ^1.32.1 to address security advisories.


## [v0.3.1](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.3.1) - 2026-10-15

### Changed
- seedance-2.0, seedance-2.0-fast, and seedance-2-mini text_to_video accept duration_seconds -1 (automatic) in addition to 4-15.
- Declare the 16:9 server default for aspect_ratio on seedance-2.0, seedance-2.0-fast and seedance-2-mini, and the true default for generate_audio on seedance-2.0 and seedance-2.0-fast text_to_video.
- Seedance 2.5 prompts now accept up to 20480 characters.


## [v0.3.0](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.3.0) - 2026-09-30

### Changed
- Send tool arguments to the service without local model, enum, range, required-field, or cross-field validation. Tool descriptions still list declared types and known values.
  Migration: Invalid arguments now return the service's error, including its message, instead of a local tool-input rejection.
- Accept only auto for aspect_ratio when seedance-2.5 receives first_frame_image_url, and document the 720p output_resolution default and the generate_audio defaults on text_to_video.
  Migration: Set aspect_ratio to auto, or omit it, when you pass first_frame_image_url to seedance-2.5.
- Depend on @runapi.ai/mcp-core 0.4.5 and send task creation and lookup to each tool's published route.


## [v0.2.0](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.2.0) - 2026-08-21

### Added
- Accept 1080p output resolution for Seedance 2.5 video generation.


## [v0.1.12](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.12) - 2026-08-12

### Added
- Expose Seedance 2.5 fields and validation through the Seedance MCP server.


## [v0.1.11](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.11) - 2026-08-04

### Changed
- Resolve MCP prices from the RunAPI Price Schedule API instead of embedded package data.


## [v0.1.10](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.10) - 2026-07-29

### Removed
- Remove seedance-v1-lite from the Seedance MCP contract and pricing data.
  Migration: Use seedance-v1-pro or another supported Seedance model.

### Fixed
- Refresh supported Seedance pricing metadata from the current RunAPI catalog.


## [v0.1.9](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.9) - 2026-07-21

### Added
- Add optional `seed` support for Seedance 1.5 Pro and V1 Pro Fast tools with integer range validation.

### Changed
- Refresh the generated server for current contract-driven endpoint handling.


## [v0.1.8](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.8) - 2026-07-20

### Fixed
- Validate model-specific image, video, and audio collection limits from the generated contract.


## [v0.1.7](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.7) - 2026-07-08

### Changed
- Add Seedance 2.0 4K data to the MCP server.

## [v0.1.6](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.6) - 2026-07-08

### Fixed
- Publish corrected MCP runtime metadata for the login release.

## [v0.1.5](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.5) - 2026-07-08

### Changed
- Publish MCP login onboarding, optional API key metadata, and the updated core dependency.

## [v0.1.4](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.4) - 2026-06-24

### Changed
- Publish MCP server v0.1.4.
- Pin the package to @runapi.ai/mcp-core v0.1.3.
- Refresh package and MCP Registry metadata for this release.

## [v0.1.3](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.3) - 2026-06-24

### Changed
- Refresh public README metadata for the focused Seedance MCP package.

### Fixed
- Correct the GitHub repository badge URL so package README badges render cleanly on npm and GitHub.

## [v0.1.2](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.2) - 2026-06-24

### Changed
- Refresh the public README with focused install paths, model links, and agent prompt examples.
- Update npm and GitHub metadata for developer discovery.
- Keep server.json and packaged contract/pricing data aligned with the release artifact.

## [v0.1.1](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.1) - 2026-06-24

### Changed
- Distinct per-line README, npm keywords/description, and GitHub topics for Seedance so the package is discoverable on its own name and capabilities. No tool, schema, or behavior changes.

## [v0.1.0](https://github.com/runapi-ai/seedance-mcp/releases/tag/v0.1.0) - 2026-06-24

### Added
- Initial release of the Seedance MCP server: create tasks, poll their status, and check pricing for every Seedance model with a single RunAPI API key.

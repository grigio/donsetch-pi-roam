## [Unreleased]

### Changed

- Fence donsetch failure text as untrusted data as well as successful tool output.
- Send MCP cancellation notifications on request timeouts, not only aborts.
- Reject malformed MCP responses safely, stop waiting for session startup on abort, and trim idle sessions back to the four-session limit after calls finish.
- Add the MIT license text and clarify the environment and standalone install instructions.

## [0.1.0]

### Added

- First version with `web_search`, `web_fetch`, `web_crawl`, and `web_screenshot`, backed by donsetch v5.7.17 through its MCP server.

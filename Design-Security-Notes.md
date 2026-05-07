# Security Notes

Security here mostly means being disciplined with input, errors, and data handling. It does not need drama, but it does need to be real.

## Minimum Security Coverage

- Validate all inputs server-side
- Reject oversized inputs cleanly
- Reject out-of-range values cleanly
- Handle malformed timestamps without crashing
- Return useful error messages without exposing raw exceptions

## Practical Examples

- A wildly long `site_id` should be rejected gracefully.
- Negative or impossible readings should not be accepted just because the request shape is valid JSON.
- A bad timestamp should not take the API down or leak a stack trace.

## Ownership

P3 owns the backend validation path, but security checks should still be visible in reviews because poor assumptions here affect everyone downstream.

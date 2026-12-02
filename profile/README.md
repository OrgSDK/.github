# OrgSDK

When your coding agent works out how to do a recurring job, save the working steps in your repository. The next time the job comes up, the agent can find the action, read its TypeScript and run the same tested version with a different input.

[Use OrgSDK in your project](https://orgsdk.ai/) · [Read the source](https://github.com/OrgSDK/OrgSDK) · [Report an issue](https://github.com/OrgSDK/OrgSDK/issues)

## What travels with the repository

A named session lets your agent try code, inspect a result and correct a failed step. Once a check works, the agent can save it with input and output definitions and tests. Commit that action version and its package pins. Another caller can clone the project and replay the exact version through the CLI or its own coding harness. Session history and browser sign-ins stay private.

For a small worked example, try checking a dashboard for a project name. One match identifies a row. Two matches tell the agent to ask which one you want. The same action handles both lists. [Try the project-name check](https://github.com/OrgSDK/OrgSDK/blob/main/docs/headless.md#save-the-part-worth-repeating)

## About the project

[Connor Fraser-Grant](https://github.com/Fraser-Grant) builds OrgSDK in Brisbane, Australia. The source is available under the OrgSDK Source-Available License. [License terms](https://github.com/OrgSDK/OrgSDK/blob/main/LICENSE)

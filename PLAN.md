# Plan for Moving Stateful Session Management to the Model

## Objective

Refactor the current architecture to move stateful session management from the provider to the model. This will enhance modularity and maintainability.

## Considerations for Global Model Management

To optimize resource usage and improve user experience, consider implementing a global model management system. This would allow sharing of loaded models across different sessions, particularly useful for large models loaded into GPU memory.

### Global Model Management Design

- **Global Session Manager**:
  - Implement a global session manager to track loaded models.
  - Allow models to be shared across different `llama()` calls to prevent redundant loading.

- **Configurable Options**:
  - Provide configuration options to enable or disable global session management.
  - Allow users to specify whether a model should be loaded globally or locally.

- **Opt-Out Mechanism**:
  - Design an API to allow users to opt out of global session management when needed.
  - Ensure that opting out is straightforward and does not disrupt existing workflows.

### API Design for Global Management

- **Loading Models**:
  - `llama(modelIdentifier, { global: true })`: Load a model globally (default behavior).
  - `llama(modelIdentifier, { global: false })`: Load a model locally, bypassing the global manager.

- **Managing Sessions**:
  - `getGlobalSession(modelIdentifier)`: Retrieve a global session if available.
  - `releaseGlobalSession(modelIdentifier)`: Release a global session when no longer needed.

- **Manual Unloading**:
  - `unloadGlobalModel(modelIdentifier)`: Manually unload a model from the global cache.

- **Automatic Unloading**:
  - Implement a mechanism to automatically unload models after a period of inactivity.
  - Provide configuration options to set the inactivity timeout.

- **User Experience**:
  - Ensure that the API is intuitive and aligns with existing usage patterns.
  - Provide clear documentation and examples to guide users in leveraging global model management.

## Steps

### 1. Analyze Current Architecture

- **Identify Stateful Components**:
  - Review the provider class to identify stateful components such as session management and context handling.
  - Document the current flow of session initialization, usage, and termination.

### 2. Design Model-Based Session Management

- **Create a Session Manager in the Model**:
  - Design a class or module within the model to handle stateful components.
  - Define methods for:
    - Initializing sessions
    - Managing session state
    - Terminating sessions

### 3. Refactor Provider Class

- **Remove Stateful Logic**:
  - Extract session management logic from the provider.
  - Ensure the provider interacts with the model's session management methods.

### 4. Implement Model-Based Session Management

- **Develop Session Management in the Model**:
  - Implement the methods defined in the design phase.
  - Ensure that session creation, reuse, and termination are handled within the model.

### 5. Update Initialization Logic

- **Adjust Initialization Process**:
  - Modify the initialization process to delegate session handling to the model.
  - Ensure lazy loading and session reuse are managed by the model.

### 6. Refactor Example Files

- **Update Examples**:
  - Refactor example files to demonstrate the new session management approach.
  - Ensure examples are clear and align with the updated architecture.

### 7. Testing

- **Write Tests**:
  - Develop unit and integration tests to verify the correctness of the new session management.
  - Ensure tests cover session creation, usage, reuse, and termination.

### 8. Update Documentation

- **Revise README.md and Other Docs**:
  - Update documentation to reflect changes in session management.
  - Provide clear examples and explanations of the new structure.

### 9. Review and Iterate

- **Code Review and Feedback**:
  - Conduct code reviews to gather feedback on the refactoring.
  - Iterate on the implementation based on feedback.

## Timeline

- **Week 1**: Analyze current architecture and design model-based session management.
- **Week 2**: Refactor provider class and implement model-based session management.
- **Week 3**: Update initialization logic and refactor example files.
- **Week 4**: Testing, documentation updates, and review.

## Conclusion

This plan outlines a structured approach to refactor session management, enhancing the modularity and maintainability of the codebase. By moving stateful logic to the model, we aim to achieve a cleaner separation of concerns and improve overall code quality.
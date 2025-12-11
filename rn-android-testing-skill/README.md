# React Native Android Testing Skill

A comprehensive Claude Code skill for testing React Native Android applications.

## Overview

This skill provides expert guidance and assistance for testing React Native Android apps, covering:

- **Unit Testing** with Jest
- **Component Testing** with React Native Testing Library
- **E2E Testing** with Detox
- **Android-Specific Testing** considerations
- **Testing Patterns** and best practices

## Installation

### Option 1: Install from ZIP

1. Extract the ZIP file
2. Copy the `rn-android-testing-skill` folder to your Claude Code skills directory
3. Restart Claude Code or reload skills

### Option 2: Manual Installation

1. Create a new directory in your Claude Code skills folder
2. Copy all files from this skill into that directory
3. Restart Claude Code

## Usage

### Activating the Skill

In Claude Code, use the skill command:

```
Use the rn-android-testing skill to help me write tests for my component
```

Or invoke it directly:

```
@skill:rn-android-testing Write tests for my Login component
```

### What This Skill Can Help With

#### Component Testing
- Writing tests for React Native components
- Testing user interactions (press, input, gestures)
- Testing component rendering and props
- Snapshot testing

#### Integration Testing
- Testing navigation flows
- Testing state management (Redux, Context, etc.)
- Testing API integrations
- Testing component interactions

#### E2E Testing with Detox
- Setting up Detox for Android
- Writing end-to-end test flows
- Testing complete user journeys
- Android-specific E2E scenarios

#### Android-Specific Testing
- Permission handling tests
- Back button behavior
- Deep linking tests
- Android lifecycle testing

#### Setup and Configuration
- Jest configuration for React Native
- Detox setup for Android
- Mock setup for native modules
- CI/CD integration

## Features

### Expert Knowledge

The skill includes comprehensive knowledge about:

- Jest and React Native Testing Library APIs
- Detox E2E testing framework
- Common testing patterns and anti-patterns
- Android-specific testing considerations
- Best practices for maintainable tests

### Code Examples

Includes ready-to-use examples for:

- Component rendering tests
- User interaction tests
- Async operation tests
- Navigation tests
- State management tests
- E2E test flows
- Permission handling
- And more...

### Setup Assistance

Complete setup guides for:

- Initial Jest configuration
- React Native Testing Library setup
- Detox installation and configuration
- Android emulator setup
- CI/CD integration
- Common troubleshooting

## Example Interactions

### Writing Component Tests

```
Use the rn-android-testing skill to write tests for my LoginForm component
that validates email and password input
```

### E2E Testing

```
Use the rn-android-testing skill to create E2E tests for the checkout flow
in my e-commerce app
```

### Setup Help

```
Use the rn-android-testing skill to help me set up Detox for Android testing
```

### Debugging Tests

```
Use the rn-android-testing skill to help debug why my navigation tests are failing
```

## Knowledge Base

This skill includes:

1. **system-prompt.md**: Core expertise and approach
2. **testing-patterns.md**: Common patterns and code examples
3. **setup-guide.md**: Detailed setup and configuration guides

## Testing Stack Covered

- **Jest**: JavaScript testing framework
- **React Native Testing Library**: Component testing utilities
- **Detox**: E2E testing for React Native
- **@testing-library/react-hooks**: Custom hooks testing
- **jest-expo**: For Expo projects

## Best Practices Included

- Test user behavior, not implementation
- Use accessible queries for component selection
- Properly mock external dependencies
- Write isolated, independent tests
- Maintain fast test execution
- Focus on meaningful coverage
- Android-specific considerations

## Requirements

This skill assumes you're working with:

- React Native (any recent version)
- Android development environment
- Node.js and npm/yarn
- Android SDK and emulator (for E2E tests)

## Contributing

To improve this skill:

1. Edit the knowledge base files
2. Update the system prompt
3. Add new examples to testing-patterns.md
4. Enhance setup guides with new configurations

## Support

For issues or questions:

- Check the setup-guide.md for troubleshooting
- Review testing-patterns.md for examples
- Consult React Native Testing Library docs
- Refer to Detox documentation for E2E testing

## Version

**Version**: 1.0.0

## License

This skill is provided as-is for use with Claude Code.

## Related Resources

- [React Native Testing Library](https://callstack.github.io/react-native-testing-library/)
- [Jest Documentation](https://jestjs.io/)
- [Detox Documentation](https://wix.github.io/Detox/)
- [React Native Testing Guide](https://reactnative.dev/docs/testing-overview)

---

**Note**: This skill focuses specifically on React Native Android testing. While many concepts apply to iOS as well, Android-specific features and configurations are emphasized.

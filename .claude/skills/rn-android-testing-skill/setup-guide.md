# React Native Android Testing Setup Guide

## Initial Setup

### 1. Install Testing Dependencies

#### Core Testing Libraries
```bash
npm install --save-dev @testing-library/react-native @testing-library/jest-native
# or
yarn add --dev @testing-library/react-native @testing-library/jest-native
```

#### Additional Testing Utilities
```bash
npm install --save-dev @testing-library/react-hooks
# For testing custom React hooks
```

#### For Expo Projects
```bash
npm install --save-dev jest-expo
```

### 2. Configure Jest

Create or update `jest.config.js`:

```javascript
module.exports = {
  preset: 'react-native',
  setupFilesAfterEnv: ['@testing-library/jest-native/extend-expect'],
  transformIgnorePatterns: [
    'node_modules/(?!(react-native|@react-native|@react-navigation|react-native-.*)/)',
  ],
  testMatch: [
    '**/__tests__/**/*.test.[jt]s?(x)',
    '**/?(*.)+(spec|test).[jt]s?(x)',
  ],
  collectCoverageFrom: [
    'src/**/*.{js,jsx,ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/*.stories.{js,jsx,ts,tsx}',
    '!src/**/__tests__/**',
  ],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
  setupFiles: ['./jest.setup.js'],
};
```

#### For Expo Projects
```javascript
module.exports = {
  preset: 'jest-expo',
  setupFilesAfterEnv: ['@testing-library/jest-native/extend-expect'],
  transformIgnorePatterns: [
    'node_modules/(?!((jest-)?react-native|@react-native(-community)?|expo(nent)?|@expo(nent)?/.*|@expo-google-fonts/.*|react-navigation|@react-navigation/.*|@unimodules/.*|unimodules|sentry-expo|native-base|react-native-svg))',
  ],
};
```

### 3. Create Jest Setup File

Create `jest.setup.js`:

```javascript
// Mock React Native modules
jest.mock('react-native/Libraries/Animated/NativeAnimatedHelper');

// Mock AsyncStorage
jest.mock('@react-native-async-storage/async-storage', () =>
  require('@react-native-async-storage/async-storage/jest/async-storage-mock')
);

// Mock React Native Gesture Handler
jest.mock('react-native-gesture-handler', () => {
  const View = require('react-native/Libraries/Components/View/View');
  return {
    Swipeable: View,
    DrawerLayout: View,
    State: {},
    ScrollView: View,
    Slider: View,
    Switch: View,
    TextInput: View,
    ToolbarAndroid: View,
    ViewPagerAndroid: View,
    DrawerLayoutAndroid: View,
    WebView: View,
    NativeViewGestureHandler: View,
    TapGestureHandler: View,
    FlingGestureHandler: View,
    ForceTouchGestureHandler: View,
    LongPressGestureHandler: View,
    PanGestureHandler: View,
    PinchGestureHandler: View,
    RotationGestureHandler: View,
    RawButton: View,
    BaseButton: View,
    RectButton: View,
    BorderlessButton: View,
    FlatList: View,
    gestureHandlerRootHOC: jest.fn(),
    Directions: {},
  };
});

// Mock Reanimated
jest.mock('react-native-reanimated', () => {
  const Reanimated = require('react-native-reanimated/mock');
  Reanimated.default.call = () => {};
  return Reanimated;
});

// Silence the warning: Animated: `useNativeDriver` is not supported
jest.mock('react-native/Libraries/Animated/NativeAnimatedHelper');

// Mock navigation
jest.mock('@react-navigation/native', () => {
  const actualNav = jest.requireActual('@react-navigation/native');
  return {
    ...actualNav,
    useNavigation: () => ({
      navigate: jest.fn(),
      goBack: jest.fn(),
      reset: jest.fn(),
      setParams: jest.fn(),
      dispatch: jest.fn(),
    }),
    useRoute: () => ({
      params: {},
    }),
    useFocusEffect: jest.fn(),
  };
});

// Global test utilities
global.fetch = jest.fn();
```

### 4. Update package.json

Add test scripts:

```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage",
    "test:update-snapshots": "jest --updateSnapshot"
  }
}
```

## Detox E2E Testing Setup

### 1. Install Detox

```bash
npm install --save-dev detox
```

### 2. Install Detox CLI

```bash
npm install -g detox-cli
```

### 3. Initialize Detox

```bash
detox init
```

### 4. Configure Detox

Create or update `.detoxrc.js` with comprehensive configuration:

```javascript
/** @type {Detox.DetoxConfig} */
module.exports = {
  testRunner: {
    args: {
      $0: 'jest',
      config: 'e2e/jest.config.js',
      _: ['e2e/']
    },
    jest: {
      setupTimeout: 300000,      // 5 minutes for environment setup
      teardownTimeout: 30000,    // 30 seconds for teardown
      reportSpecs: true,         // Log test names
      retryAfterCircusRetries: false
    },
    retries: 2,                  // Retry failed tests
    bail: false                  // Continue after failures
  },

  behavior: {
    init: {
      exposeGlobals: true,       // Export device, element, by, etc.
      reinstallApp: true,        // Reinstall before each test session
      keepLockFile: false        // Delete lock file on start
    },
    launchApp: 'auto',           // 'auto' or 'manual'
    cleanup: {
      shutdownDevice: false      // Keep device running after tests
    }
  },

  artifacts: {
    rootDir: './artifacts',
    plugins: {
      log: 'failing',            // 'none' | 'failing' | 'all'
      screenshot: {
        enabled: true,
        keepOnlyFailedTestsArtifacts: true,
        takeWhen: {
          testStart: false,
          testDone: true,
          appNotReady: true
        }
      },
      video: 'failing',          // 'none' | 'failing' | 'all'
      instruments: 'none',       // 'none' | 'all' (iOS performance profiling)
      uiHierarchy: 'enabled'     // 'disabled' | 'enabled'
    }
  },

  logger: {
    level: 'info',               // 'fatal' | 'error' | 'warn' | 'info' | 'debug' | 'trace'
    overrideConsole: true,
    options: {
      color: true,
      showHidden: false
    }
  },

  apps: {
    'android.debug': {
      type: 'android.apk',
      binaryPath: 'android/app/build/outputs/apk/debug/app-debug.apk',
      bundleId: 'com.example.myapp',
      testBinaryPath: 'android/app/build/outputs/apk/androidTest/debug/app-debug-androidTest.apk',
      build: 'cd android && ./gradlew assembleDebug assembleAndroidTest -DtestBuildType=debug',
      start: 'react-native start',
      reversePorts: [8081],      // Reverse port for Metro bundler
      launchArgs: {
        mockServerPort: 8000
      }
    },
    'android.release': {
      type: 'android.apk',
      binaryPath: 'android/app/build/outputs/apk/release/app-release.apk',
      bundleId: 'com.example.myapp',
      testBinaryPath: 'android/app/build/outputs/apk/androidTest/release/app-release-androidTest.apk',
      build: 'cd android && ./gradlew assembleRelease assembleAndroidTest -DtestBuildType=release'
    }
  },

  devices: {
    'android.emulator': {
      type: 'android.emulator',
      device: {
        avdName: 'Pixel_4_API_34'
      },
      gpuMode: 'auto',           // 'auto' | 'host' | 'swiftshader_indirect'
      headless: false,           // Run without UI
      readonly: false,           // Create writable snapshot
    },
    'android.attached': {
      type: 'android.attached',
      device: {
        adbName: '.*'            // Physical device or regex
      }
    },
    'android.genycloud': {
      type: 'android.genycloud',
      device: {
        recipeUUID: 'your-recipe-uuid'
      }
    }
  },

  configurations: {
    'android.emu.debug': {
      device: 'android.emulator',
      app: 'android.debug'
    },
    'android.emu.release': {
      device: 'android.emulator',
      app: 'android.release',
      session: {
        debugSynchronization: 3000  // Log sync issues after 3s
      }
    },
    'android.device': {
      device: 'android.attached',
      app: 'android.release'
    }
  }
};
```

### 5. Create E2E Test Configuration

Create `e2e/jest.config.js`:

```javascript
module.exports = {
  preset: 'ts-jest',
  rootDir: '..',
  testMatch: ['<rootDir>/e2e/**/*.test.ts'],
  testTimeout: 120000,
  maxWorkers: 1,
  globalSetup: 'detox/runners/jest/globalSetup',
  globalTeardown: 'detox/runners/jest/globalTeardown',
  reporters: ['detox/runners/jest/reporter'],
  testEnvironment: 'detox/runners/jest/testEnvironment',
  verbose: true,
};
```

### 6. Create E2E Setup File

Create `e2e/setup.ts`:

```typescript
import { device } from 'detox';

beforeAll(async () => {
  await device.launchApp({
    permissions: { notifications: 'YES', camera: 'YES' },
  });
});

beforeEach(async () => {
  await device.reloadReactNative();
});
```

### 7. Android-Specific Configuration

Update `android/app/build.gradle`:

```gradle
android {
    defaultConfig {
        testBuildType System.getProperty('testBuildType', 'debug')
        testInstrumentationRunner 'androidx.test.runner.AndroidJUnitRunner'
    }
}

dependencies {
    // Detox dependencies
    androidTestImplementation('com.wix:detox:+')
    implementation 'androidx.appcompat:appcompat:1.1.0'
}
```

Create `android/app/src/androidTest/java/com/[yourapp]/DetoxTest.java`:

```java
package com.yourapp;

import com.wix.detox.Detox;
import com.wix.detox.config.DetoxConfig;

import org.junit.Rule;
import org.junit.Test;
import org.junit.runner.RunWith;

import androidx.test.ext.junit.runners.AndroidJUnit4;
import androidx.test.filters.LargeTest;
import androidx.test.rule.ActivityTestRule;

@RunWith(AndroidJUnit4.class)
@LargeTest
public class DetoxTest {
    @Rule
    public ActivityTestRule<MainActivity> mActivityRule = new ActivityTestRule<>(MainActivity.class, false, false);

    @Test
    public void runDetoxTests() {
        DetoxConfig detoxConfig = new DetoxConfig();
        detoxConfig.idlePolicyConfig.masterTimeoutSec = 90;
        detoxConfig.idlePolicyConfig.idleResourceTimeoutSec = 60;
        detoxConfig.rnContextLoadTimeoutSec = (BuildConfig.DEBUG ? 180 : 60);

        Detox.runTests(mActivityRule, detoxConfig);
    }
}
```

### 8. Build and Run E2E Tests

```bash
# Build the app for testing
detox build --configuration android.emu.debug

# Run E2E tests
detox test --configuration android.emu.debug

# Run specific test file
detox test e2e/login.test.ts --configuration android.emu.debug

# Run with logs
detox test --configuration android.emu.debug --loglevel verbose
```

## Common Setup Issues and Solutions

### Issue: Tests fail with "Cannot find module" errors
**Solution**: Update `transformIgnorePatterns` in jest.config.js to include the problematic module

### Issue: Animated module warnings
**Solution**: Add to jest.setup.js:
```javascript
jest.mock('react-native/Libraries/Animated/NativeAnimatedHelper');
```

### Issue: AsyncStorage not mocked properly
**Solution**: Install and configure the AsyncStorage mock:
```bash
npm install --save-dev @react-native-async-storage/async-storage
```

### Issue: Navigation mocks not working
**Solution**: Ensure React Navigation is properly mocked in jest.setup.js

### Issue: Detox tests timeout
**Solution**:
- Increase timeout in `.detoxrc.js`
- Check emulator is running
- Verify app builds successfully
- Check Metro bundler is running

### Issue: Android emulator not found
**Solution**:
- List available AVDs: `emulator -list-avds`
- Update `avdName` in `.detoxrc.js`
- Create new AVD if needed

## Testing Best Practices

1. **Keep tests isolated**: Each test should be independent
2. **Use testID**: Add testID prop to components for reliable selection
3. **Mock external dependencies**: APIs, native modules, navigation
4. **Test user behavior**: Focus on what users see and do
5. **Organize tests**: Use describe blocks to group related tests
6. **Use beforeEach/afterEach**: Set up and tear down test state
7. **Run tests frequently**: Integrate into CI/CD pipeline
8. **Maintain coverage**: Aim for meaningful coverage, not just high numbers
9. **Debug failing tests**: Use `--verbose` and console.log strategically
10. **Keep tests fast**: Use unit tests for logic, E2E for critical flows

## Continuous Integration Setup

### GitHub Actions Example

Create `.github/workflows/test.yml`:

```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm test -- --coverage
      - uses: codecov/codecov-action@v3
```

### Running E2E Tests in CI

```yaml
name: E2E Tests

on: [push, pull_request]

jobs:
  e2e:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - name: Install dependencies
        run: npm install
      - name: Set up Android Emulator
        uses: reactivecircus/android-emulator-runner@v2
        with:
          api-level: 31
          script: |
            npm run detox:build:android
            npm run detox:test:android
```

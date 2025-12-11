# React Native Android Testing Patterns

## Common Testing Patterns and Examples

### 1. Component Testing Patterns

#### Basic Component Rendering
```typescript
import { render } from '@testing-library/react-native';
import MyComponent from '../MyComponent';

describe('MyComponent', () => {
  it('renders with default props', () => {
    const { getByText } = render(<MyComponent />);
    expect(getByText('Default Text')).toBeTruthy();
  });

  it('renders with custom props', () => {
    const { getByText } = render(<MyComponent title="Custom" />);
    expect(getByText('Custom')).toBeTruthy();
  });
});
```

#### Testing User Interactions
```typescript
import { render, fireEvent } from '@testing-library/react-native';

describe('Button Component', () => {
  it('calls onPress when tapped', () => {
    const mockOnPress = jest.fn();
    const { getByTestId } = render(
      <Button onPress={mockOnPress} testID="submit-button" />
    );

    fireEvent.press(getByTestId('submit-button'));
    expect(mockOnPress).toHaveBeenCalledTimes(1);
  });

  it('does not call onPress when disabled', () => {
    const mockOnPress = jest.fn();
    const { getByTestId } = render(
      <Button onPress={mockOnPress} disabled testID="submit-button" />
    );

    fireEvent.press(getByTestId('submit-button'));
    expect(mockOnPress).not.toHaveBeenCalled();
  });
});
```

#### Testing Text Input
```typescript
import { render, fireEvent } from '@testing-library/react-native';

describe('TextInput Component', () => {
  it('updates value on text change', () => {
    const mockOnChange = jest.fn();
    const { getByTestId } = render(
      <Input onChangeText={mockOnChange} testID="email-input" />
    );

    fireEvent.changeText(getByTestId('email-input'), 'test@example.com');
    expect(mockOnChange).toHaveBeenCalledWith('test@example.com');
  });
});
```

#### Testing Lists and FlatList
```typescript
import { render } from '@testing-library/react-native';

describe('ItemList Component', () => {
  const mockItems = [
    { id: '1', name: 'Item 1' },
    { id: '2', name: 'Item 2' },
  ];

  it('renders all items', () => {
    const { getByText } = render(<ItemList items={mockItems} />);

    expect(getByText('Item 1')).toBeTruthy();
    expect(getByText('Item 2')).toBeTruthy();
  });

  it('shows empty state when no items', () => {
    const { getByText } = render(<ItemList items={[]} />);
    expect(getByText('No items found')).toBeTruthy();
  });
});
```

### 2. Async Testing Patterns

#### Testing API Calls
```typescript
import { render, waitFor } from '@testing-library/react-native';
import { fetchUserData } from '../api/user';

jest.mock('../api/user');

describe('UserProfile Component', () => {
  it('loads and displays user data', async () => {
    const mockUser = { name: 'John Doe', email: 'john@example.com' };
    (fetchUserData as jest.Mock).mockResolvedValue(mockUser);

    const { getByText } = render(<UserProfile userId="123" />);

    await waitFor(() => {
      expect(getByText('John Doe')).toBeTruthy();
      expect(getByText('john@example.com')).toBeTruthy();
    });
  });

  it('displays error message on API failure', async () => {
    (fetchUserData as jest.Mock).mockRejectedValue(new Error('API Error'));

    const { getByText } = render(<UserProfile userId="123" />);

    await waitFor(() => {
      expect(getByText('Failed to load user data')).toBeTruthy();
    });
  });

  it('shows loading state while fetching', () => {
    (fetchUserData as jest.Mock).mockImplementation(
      () => new Promise(() => {}) // Never resolves
    );

    const { getByTestId } = render(<UserProfile userId="123" />);
    expect(getByTestId('loading-spinner')).toBeTruthy();
  });
});
```

#### Testing Custom Hooks
```typescript
import { renderHook, waitFor } from '@testing-library/react-native';
import { useUserData } from '../hooks/useUserData';

describe('useUserData hook', () => {
  it('fetches user data successfully', async () => {
    const { result } = renderHook(() => useUserData('123'));

    expect(result.current.loading).toBe(true);

    await waitFor(() => {
      expect(result.current.loading).toBe(false);
      expect(result.current.data).toBeTruthy();
    });
  });

  it('handles errors correctly', async () => {
    const { result } = renderHook(() => useUserData('invalid'));

    await waitFor(() => {
      expect(result.current.error).toBeTruthy();
      expect(result.current.data).toBeNull();
    });
  });
});
```

### 3. Navigation Testing Patterns

#### Testing React Navigation
```typescript
import { render, fireEvent } from '@testing-library/react-native';
import { NavigationContainer } from '@react-navigation/native';

const mockNavigate = jest.fn();

jest.mock('@react-navigation/native', () => {
  const actualNav = jest.requireActual('@react-navigation/native');
  return {
    ...actualNav,
    useNavigation: () => ({
      navigate: mockNavigate,
      goBack: jest.fn(),
    }),
  };
});

describe('Navigation Tests', () => {
  it('navigates to detail screen on item press', () => {
    const { getByText } = render(<ListScreen />);

    fireEvent.press(getByText('Item 1'));
    expect(mockNavigate).toHaveBeenCalledWith('Details', { id: '1' });
  });

  it('navigates back on cancel button', () => {
    const mockGoBack = jest.fn();
    const { getByText } = render(<DetailScreen navigation={{ goBack: mockGoBack }} />);

    fireEvent.press(getByText('Cancel'));
    expect(mockGoBack).toHaveBeenCalled();
  });
});
```

### 4. State Management Testing

#### Testing Redux
```typescript
import { render } from '@testing-library/react-native';
import { Provider } from 'react-redux';
import { createStore } from 'redux';
import rootReducer from '../store/reducers';

const renderWithRedux = (
  component: React.ReactElement,
  initialState = {}
) => {
  const store = createStore(rootReducer, initialState);
  return {
    ...render(<Provider store={store}>{component}</Provider>),
    store,
  };
};

describe('Connected Component', () => {
  it('displays data from Redux store', () => {
    const initialState = {
      user: { name: 'John Doe', isLoggedIn: true },
    };

    const { getByText } = renderWithRedux(<UserGreeting />, initialState);
    expect(getByText('Welcome, John Doe')).toBeTruthy();
  });
});
```

#### Testing Context
```typescript
import { render } from '@testing-library/react-native';
import { ThemeProvider } from '../contexts/ThemeContext';

const renderWithTheme = (component: React.ReactElement, theme = 'light') => {
  return render(
    <ThemeProvider value={{ theme }}>
      {component}
    </ThemeProvider>
  );
};

describe('Themed Component', () => {
  it('applies light theme styles', () => {
    const { getByTestId } = renderWithTheme(<ThemedButton />, 'light');
    const button = getByTestId('themed-button');

    expect(button.props.style).toContain({ backgroundColor: '#FFFFFF' });
  });

  it('applies dark theme styles', () => {
    const { getByTestId } = renderWithTheme(<ThemedButton />, 'dark');
    const button = getByTestId('themed-button');

    expect(button.props.style).toContain({ backgroundColor: '#000000' });
  });
});
```

### 5. Android-Specific Testing

#### Testing Android Permissions
```typescript
import { PermissionsAndroid } from 'react-native';

jest.mock('react-native/Libraries/PermissionsAndroid/PermissionsAndroid', () => ({
  request: jest.fn(),
  check: jest.fn(),
  PERMISSIONS: {
    CAMERA: 'android.permission.CAMERA',
  },
  RESULTS: {
    GRANTED: 'granted',
    DENIED: 'denied',
  },
}));

describe('Camera Permission', () => {
  it('requests camera permission', async () => {
    (PermissionsAndroid.request as jest.Mock).mockResolvedValue('granted');

    const result = await requestCameraPermission();
    expect(result).toBe('granted');
    expect(PermissionsAndroid.request).toHaveBeenCalledWith(
      PermissionsAndroid.PERMISSIONS.CAMERA
    );
  });
});
```

#### Testing Back Button Handler
```typescript
import { BackHandler } from 'react-native';
import { render } from '@testing-library/react-native';

describe('Back Button Handling', () => {
  it('handles Android back button', () => {
    const mockExit = jest.fn();
    render(<ExitConfirmScreen onExit={mockExit} />);

    // Simulate back button press
    BackHandler.mockPressBack();

    expect(mockExit).toHaveBeenCalled();
  });
});
```

### 6. E2E Testing with Detox

#### Login Flow
```typescript
describe('Login Flow', () => {
  beforeAll(async () => {
    await device.launchApp();
  });

  beforeEach(async () => {
    await device.reloadReactNative();
  });

  it('should login successfully with valid credentials', async () => {
    await element(by.id('email-input')).typeText('user@example.com');
    await element(by.id('password-input')).typeText('password123');
    await element(by.id('login-button')).tap();

    await expect(element(by.id('home-screen'))).toBeVisible();
    await expect(element(by.text('Welcome'))).toBeVisible();
  });

  it('should show error with invalid credentials', async () => {
    await element(by.id('email-input')).typeText('invalid@example.com');
    await element(by.id('password-input')).typeText('wrong');
    await element(by.id('login-button')).tap();

    await expect(element(by.text('Invalid credentials'))).toBeVisible();
  });
});
```

#### Scrolling and List Testing
```typescript
describe('Product List', () => {
  it('should scroll through product list', async () => {
    await element(by.id('product-list')).scroll(300, 'down');
    await expect(element(by.text('Product 20'))).toBeVisible();
  });

  it('should tap on product item', async () => {
    await element(by.id('product-item-1')).tap();
    await expect(element(by.id('product-detail-screen'))).toBeVisible();
  });
});
```

#### Navigation Flow Testing
```typescript
describe('Navigation Flow', () => {
  it('should navigate through app screens', async () => {
    // Home -> Settings
    await element(by.id('settings-tab')).tap();
    await expect(element(by.id('settings-screen'))).toBeVisible();

    // Settings -> Profile
    await element(by.id('profile-button')).tap();
    await expect(element(by.id('profile-screen'))).toBeVisible();

    // Back to Settings
    await element(by.id('back-button')).tap();
    await expect(element(by.id('settings-screen'))).toBeVisible();
  });
});
```

#### WebView Testing
```javascript
describe('WebView', () => {
  beforeEach(async () => {
    await device.reloadReactNative();
    await element(by.text('WebView')).tap();
  });

  it('should login successfully in WebView', async () => {
    // Assert the welcome message is not visible before login
    await expect(web.element(by.web.id('welcome_message'))).not.toExist();

    // Fill username and password
    await web.element(by.web.id('username')).typeText('John Doe');
    await web.element(by.web.id('password')).typeText('123456789');

    // Press the login button
    await web.element(by.web.id('login')).tap();

    // Assert the login was successful
    await expect(web.element(by.web.id('welcome_message')))
      .toHaveText('Welcome, John Doe!');
  });

  it('should interact with web elements', async () => {
    // Match web elements by various selectors
    await expect(web.element(by.web.id('pageHeadline'))).toExist();
    await expect(web.element(by.web.tag('body'))).toExist();
    await expect(web.element(by.web.className('specialParagraph'))).toExist();
    await expect(web.element(by.web.cssSelector('.nav-item.active'))).toExist();
    await expect(web.element(by.web.xpath('//p[@class="specialParagraph"]'))).toExist();

    // Access by index
    await expect(web.element(by.web.tag('p')).atIndex(0)).toExist();
  });

  it('should type in web input fields', async () => {
    const inputElement = web.element(by.web.id('fname'));

    // Type text
    await inputElement.typeText('Tester');
    await expect(inputElement).toHaveText('Tester');

    // Replace text
    await inputElement.replaceText('New Name');
    await expect(inputElement).toHaveText('New Name');

    // Clear text
    await inputElement.clearText();
  });

  it('should work with specific WebView', async () => {
    // Target specific WebView by native matcher
    const webView = web(by.id('myWebView'));
    await expect(webView.element(by.web.id('content'))).toExist();
  });
});
```

#### TypeScript Detox Test Example
```typescript
import { expect } from 'detox';

describe('Login Screen', () => {
  it('should login with correct credentials', async () => {
    const email: string = 'test@example.com';
    const password: string = 'password123';

    await element(by.id('emailInput')).typeText(email);
    await element(by.id('passwordInput')).typeText(password);
    await element(by.id('loginButton')).tap();

    expect(await element(by.id('welcomeMessage'))).toBeVisible();
  });

  it('should show validation errors', async () => {
    await element(by.id('loginButton')).tap();

    await expect(element(by.text('Email is required'))).toBeVisible();
    await expect(element(by.text('Password is required'))).toBeVisible();
  });
});
```

#### Advanced Element Matchers
```typescript
describe('Advanced Matchers', () => {
  it('should use various matchers', async () => {
    // Match by ID
    await expect(element(by.id('submit-button'))).toBeVisible();

    // Match by text
    await expect(element(by.text('Login'))).toBeVisible();

    // Match by label (accessibility)
    await expect(element(by.label('Email Input'))).toBeVisible();

    // Match by type
    await expect(element(by.type('RCTTextInput'))).toExist();

    // Match with multiple matchers
    await expect(
      element(by.id('email-input').withAncestor(by.id('login-form')))
    ).toBeVisible();

    // Match with text and parent
    await expect(
      element(by.text('Submit').and(by.type('android.widget.Button')))
    ).toBeVisible();
  });
});
```

#### Device and App Control
```typescript
describe('Device Control', () => {
  it('should control device and app', async () => {
    // Reload React Native
    await device.reloadReactNative();

    // Send app to background and bring back
    await device.sendToHome();
    await device.launchApp({ newInstance: false });

    // Terminate and relaunch
    await device.terminateApp();
    await device.launchApp({ newInstance: true });

    // Set device orientation
    await device.setOrientation('landscape');
    await device.setOrientation('portrait');

    // Take screenshot
    await device.takeScreenshot('test-screenshot');

    // Set location (iOS)
    await device.setLocation(32.0853, 34.7818);
  });
});
```

### 7. Snapshot Testing

```typescript
import { render } from '@testing-library/react-native';

describe('Component Snapshots', () => {
  it('matches snapshot', () => {
    const { toJSON } = render(<MyComponent title="Test" />);
    expect(toJSON()).toMatchSnapshot();
  });

  it('matches snapshot with different props', () => {
    const { toJSON } = render(<MyComponent title="Different" variant="primary" />);
    expect(toJSON()).toMatchSnapshot();
  });
});
```

### 8. Accessibility Testing

```typescript
import { render } from '@testing-library/react-native';

describe('Accessibility', () => {
  it('has correct accessibility labels', () => {
    const { getByLabelText } = render(<LoginForm />);

    expect(getByLabelText('Email address')).toBeTruthy();
    expect(getByLabelText('Password')).toBeTruthy();
    expect(getByLabelText('Login button')).toBeTruthy();
  });

  it('has proper accessibility roles', () => {
    const { getByRole } = render(<MyButton title="Submit" />);
    expect(getByRole('button')).toBeTruthy();
  });
});
```

## Best Practices

1. **Use testID for reliable selection** in Detox tests
2. **Mock external dependencies** (APIs, native modules)
3. **Test user behavior**, not implementation
4. **Keep tests isolated** - each test should be independent
5. **Use descriptive test names** - explain what is being tested
6. **Organize tests logically** - group related tests with describe blocks
7. **Clean up after tests** - reset mocks, clear state
8. **Test edge cases** - empty states, errors, loading states
9. **Avoid testing library internals** - test public APIs only
10. **Keep tests fast** - use appropriate test types (unit vs E2E)

# UserService

To write a JUnit test for your UserService class, we will use Spring Boot's testing framework. We'll create a test class that mocks the dependencies (RoleRepository and UserRepository) and tests the methods in UserService.

```java
package com.example.carbuddy.service;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

import java.util.Optional;
import java.util.List;
import java.util.ArrayList;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;

import com.example.carbuddy.entity.User;
import com.example.carbuddy.entity.Item;
import com.example.carbuddy.repository.RoleRepository;
import com.example.carbuddy.repository.UserRepository;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
public class UserServiceTest {

    @Mock
    private RoleRepository roleRepository;

    @Mock
    private UserRepository userRepository;

    @InjectMocks
    private UserService userService;

    private User user;
    private List<User> userList;
    private BCryptPasswordEncoder passwordEncoder;

    @BeforeEach
    void setUp() {
        user = new User();
        user.setId(1L);
        user.setUsername("testuser");
        user.setEmail("testuser@example.com");
        user.setPassword("password");

        userList = new ArrayList<>();
        userList.add(user);

        passwordEncoder = new BCryptPasswordEncoder();
    }

    @Test
    void testGetAllUsers() {
        when(userRepository.findAll()).thenReturn(userList);

        List<User> result = userService.getAllUsers();
        assertEquals(1, result.size());
        assertEquals("testuser", result.get(0).getUsername());
    }

    @Test
    void testGetUserById() {
        when(userRepository.findById(1L)).thenReturn(Optional.of(user));

        User result = userService.getUserById(1L);
        assertEquals("testuser", result.getUsername());
    }

    @Test
    void testGetUserByEmail() {
        when(userRepository.findByEmail("testuser@example.com")).thenReturn(user);

        User result = userService.getUserByEmail("testuser@example.com");
        assertEquals("testuser", result.getUsername());
    }

    @Test
    void testUpdateUser() {
        User updatedUser = new User();
        updatedUser.setUsername("updateduser");
        updatedUser.setEmail("updateduser@example.com");

        when(userRepository.findById(1L)).thenReturn(Optional.of(user));
        when(roleRepository.findRoleByName("ADMIN")).thenReturn(null);
        when(userRepository.save(any(User.class))).thenReturn(updatedUser);

        User result = userService.updateUser(1L, updatedUser, "off");
        assertEquals("updateduser", result.getUsername());
        assertEquals("updateduser@example.com", result.getEmail());
    }

    @Test
    void testDeleteUser() {
        doNothing().when(userRepository).deleteById(1L);

        userService.deleteUser(1L);

        verify(userRepository, times(1)).deleteById(1L);
    }

    @Test
    void testCreateUser() {
        when(userRepository.findByUsername("testuser")).thenReturn(null);
        when(roleRepository.findRoleByName("USER")).thenReturn(null);
        when(userRepository.save(any(User.class))).thenReturn(user);

        userService.createUser(user);

        verify(userRepository, times(1)).save(any(User.class));
    }

    @Test
    void testGetAllItemsByUsername() {
        Item item = new Item();
        List<Item> items = new ArrayList<>();
        items.add(item);

        user.setItems(items);
        when(userRepository.findByUsername("testuser")).thenReturn(user);

        List<Item> result = userService.getAllItemsByUsername("testuser");
        assertEquals(1, result.size());
    }
}
```

This test class covers all the methods in your UserService class, mocking the dependencies and verifying the behavior of each method. Make sure to have the necessary dependencies for JUnit and Mockito in your `pom.xml`or build file to run these tests successfully.

## `@mock` vs `@InjectMocks`

`@Mock` and `@InjectMocks` serve different purposes:

### `@Mock`
- Purpose: Creates a mock instance of a class or interface. This mock object can be used to stub methods and verify interactions.
- Usage: Typically used to create mock objects for the dependencies of the class under test.

### `@InjectMocks`
- Purpose: Creates an instance of the class under test and injects the mock instances created with @Mock (or Mockito.mock()) into it.
- Usage: Used to create and initialize the instance of the class being tested, ensuring its dependencies are mocked and injected automatically.

### How they work together

When you use @InjectMocks, Mockito will scan the instance of the class under test (in this case, UserService) and inject the mocks (annotated with @Mock) into it. This is useful for setting up your test environment without having to manually inject dependencies.

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
public class UserServiceTest {

    @Mock
    private UserRepository userRepository; // Mocking UserRepository

    @Mock
    private RoleRepository roleRepository; // Mocking RoleRepository

    @InjectMocks
    private UserService userService; // Injecting mocks into UserService

    @BeforeEach
    void setUp() {
        // Initialization before each test
    }

    @Test
    void testGetUserById() {
        User user = new User();
        user.setId(1L);
        user.setUsername("testuser");

        when(userRepository.findById(1L)).thenReturn(Optional.of(user));

        User result = userService.getUserById(1L);
        assertEquals("testuser", result.getUsername());
    }
}
```

This combination simplifies the setup of unit tests by automating the injection of dependencies, ensuring your class under test is correctly initialized with mocked dependencies.

## How to Run

You can run/execute JUnit unit tests in several ways, depending on your development environment and preferences. Some common options:
- IDE: Right-click options to run individual tests, classes, or packages.
- Maven: Use mvn test command.
- Gradle: Use ./gradlew test command.
- JUnit Platform Console: Use java -jar junit-platform-console-standalone-x.y.z.jar.
- Build Script: Create a custom script to run tests.
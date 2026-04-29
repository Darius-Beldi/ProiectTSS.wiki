# Function to test : AuthenticationService.Login(String email, String password) 
A function that tests if the input email and password are a valid combination for a user 

### Function Code

<img width="1017" height="583" alt="image" src="https://github.com/user-attachments/assets/a564804d-6b8e-4c36-869c-cfb67ac434c6" />


### Control Flow Graph
<img width="300" height="1450" alt="ControlFlowDiagram" src="https://github.com/user-attachments/assets/a9183892-f97f-4953-8286-661e33b05578" />


For coverage testing we used the ```Mokito``` library to make mocks to simulate database entries. 

```java
    @InjectMocks
    private AuthenticationService authenticationService;
    @Mock
    private AuditService auditService;
    @Mock
    private PreparedStatement checkForExistingEmailStatement;
    @Mock
    private PreparedStatement getPasswordStatement;
    @Mock
    private PreparedStatement getUserStatement;
    @Mock
    private ResultSet rsEmail;
    @Mock
    private ResultSet rsPassword;
    @Mock
    private ResultSet rsUser;
```

## 1) Instruction Coverage 
```testLoginSuccess()```  tests almost all the lines (doesn't make sense to test for the else, because they all lead to ```return null```)
```java
public void testLoginSuccess() throws SQLException, NoSuchAlgorithmException {
        // Arrange
        String email = "test@example.com";
        String password = "password";
        String hashedPassword = AuthenticationService.Crypt(password);
        Date birthDate = new Date();

        when(checkForExistingEmailStatement.executeQuery()).thenReturn(rsEmail);
        when(rsEmail.next()).thenReturn(true);
        when(rsEmail.getString(1)).thenReturn(email);

        when(getPasswordStatement.executeQuery()).thenReturn(rsPassword);
        when(rsPassword.next()).thenReturn(true);
        when(rsPassword.getString(1)).thenReturn(hashedPassword);

        when(getUserStatement.executeQuery()).thenReturn(rsUser);
        when(rsUser.next()).thenReturn(true);
        when(rsUser.getInt(1)).thenReturn(1);
        when(rsUser.getString(2)).thenReturn("John");
        when(rsUser.getString(3)).thenReturn("Doe");
        when(rsUser.getDate(4)).thenReturn(new java.sql.Date(birthDate.getTime()));
        when(rsUser.getString(5)).thenReturn(email);
        when(rsUser.getString(6)).thenReturn(hashedPassword);

        // Act
        User user = authenticationService.login(email, password);

        // Assert
        assertNotNull(user);
        assertEquals(1, user.getIdUser());
        assertEquals("John", user.getFirstName());
        verify(auditService, times(1)).logAction("Logged in successfully for user: 1");
    }
```


## 2) Decision Coverage 
The tests : 
- ```testLoginEmailNotFound()```
- ```testLoginWrongPassword()```
- ```testLoginUserNotFoundAfterPasswordMatch()```
- ```testLoginPasswordResultNotAvailable()```

All those test for when the if clauses are ```false``` and go to line 30, ```return  null```


## 3) Conditional Coverage 
This function checks if the User object has any of the string fields ```null```
```java 
 public boolean isNull(){
        if (FirstName == null || LastName == null || BirthDate == null || Email == null || Password == null)
            return true;
        else
            return false;
    }
```

The conditional coverage tests are the following : 
- ```testIsNullAllFieldsPresent()```
- ```testIsNullFirstNameNull()```
- ```testIsNullLastNameNull()```
- ```testIsNullBirthDateNull()```
- ```testIsNullEmailNull()```
- ```testIsNullPasswordNull()```

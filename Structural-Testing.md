# Function to test : AuthenticationService.Login(String email, String password) 
A function that tests if the input email and password are a valid combination for a user 
```
public User login(String email, String password) throws SQLException, NoSuchAlgorithmException {
        checkForExistingEmailStatement.setString(1, email);
        ResultSet rs = checkForExistingEmailStatement.executeQuery();
        String foundEmail = "";
        if(rs.next()){
            foundEmail = rs.getString(1);
        }

        if(foundEmail.equals(email)){
            getPasswordStatement.setString(1, email);
            ResultSet passwordResult = getPasswordStatement.executeQuery();
            if(passwordResult.next()){
                if(passwordResult.getString(1).equals(Crypt(password))){
                    getUserStatement.setString(1, foundEmail);
                    ResultSet rsUser = getUserStatement.executeQuery();
                    if(rsUser.next()){
                        int id = rsUser.getInt(1);
                        String firstName = rsUser.getString(2);
                        String lastName = rsUser.getString(3);
                        Date birthDate = rsUser.getDate(4);
                        String userEmail = rsUser.getString(5);
                        String userPassword = rsUser.getString(6);

                        auditService.logAction("Logged in successfully for user: " +  id);
                        return new User(id, firstName, lastName, birthDate, userEmail, userPassword, true, new ArrayList<>());
                    }
                }
            }
        }
        return null;
    }
```
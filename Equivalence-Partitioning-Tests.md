# Function 1 : AuthenticationService.Crypt(String input)
 A function that takes a string and hashes it for security using MD5 algorithm.
```java
public static String Crypt(String input) throws NoSuchAlgorithmException {
        MessageDigest md = MessageDigest.getInstance("MD5");
        md.update(input.getBytes());
        byte[] digest = md.digest();

        // Convert byte array to hexadecimal string
        StringBuilder hexString = new StringBuilder();
        for (byte b : digest) {
            String hex = Integer.toHexString(0xff & b);
            if (hex.length() == 1) {
                hexString.append('0');
            }
            hexString.append(hex);
        }

        return hexString.toString();
    }
```
 The equivalence classes are either ```NULL``` or a String of ```length > 0```.

This function is passing both tests

# Function 2 : Card.Card(Integer idUser, String cardName)
A constructor for the class Models.Card  
```java
public Card(Integer _idUser, String _CardName) throws SQLException, NoSuchAlgorithmException {
        generatedIdCard += 1;
        CardName = _CardName;


        Name = userService.userFirstName(_idUser);
        Name += userService.userLastName(_idUser);

        IBAN = generateIBAN();
        Number = generateNumber();
        Month = rand.nextInt(12) + 1;
        Year = 25 + rand.nextInt(7);
        CVV = generateCVV();
        Balance = 200;
        idCard = generatedIdCard;
        idUser = _idUser;
        cardService.insertIntoDatabase(this);
    }
```
 The equivalence classes are either ```NULL``` or a String of ```length > 0```.

This function doesn't have an edge case for when the card name is passed to it as ```NULL```


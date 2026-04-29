# Function 1 : User.Crypt(String input)
A method that, given a string, hashes it using the MD5 algorithm.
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

The boundaries are based on the input string's length: 
- ```Empty```
- ```1 char```
- ```a typical length```
- ```very long length``` 

All the tests passed!

# Function 2 : User.UpdateCards(List<Card> _cards)
A function that updates the user's cards list.
```java
public void UpdateCards(List<Card> _cards){
        cards = _cards;
    }
```
The boundaries are based on the input list's length: 
- ```Empty```
- ```1 item```
- ```more items```

All the tests passed!


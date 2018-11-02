In this post, we will write a Java Program to reverse a given String. We show you 5 different ways we can reverse the String.
5 Methods to Reverse a String
## 1. Reverse With String Concat
```java
public static final String reverseWithStringConcat(String string) {
    String output = new String();
    for (int i = (string.length() - 1); i >= 0; i--) {
        output += (string.charAt(i));
    }
    display(string, output);
    return output;
}
``
## 2. Reverse With StringBuilder
```java
public static final String reverseWithStringBuilder(String string) {
    final StringBuilder builder = new StringBuilder();
    for (int i = (string.length() - 1); i >= 0; i--) {
        builder.append(string.charAt(i));
    }
    display(string, builder.toString());
    return builder.toString();
}
```
## 3. Reverse With StringBuilder Builtin Method - reverse()
```java
public static final String reverseWithStringBuilderBuiltinMethod(String string) {
    final StringBuilder builder = new StringBuilder(string);
    display(string, builder.reverse().toString());
    return builder.reverse().toString();
}
```
## 4. Reverse With Swapping characters
```java
public static final String reverseWithSwaps(String string) {
    final char[] array = string.toCharArray();
    final int length = array.length - 1;
    final int half = (int) Math.floor(array.length / 2);

    char c;
    for (int i = length; i >= half; i--) {
        c = array[length - i];
        array[length - i] = array[i];
        array[i] = c;
    }
    display(string, String.valueOf(array));
    return String.valueOf(array);
}
```
## 5. Reverse with XOR(^) operator
```java
public static final String reverseWithXOR(String string) {
    final char[] array = string.toCharArray();
    final int length = array.length;
    final int half = (int) Math.floor(array.length / 2);

    for (int i = 0; i < half; i++) {
        array[i] ^= array[length - i - 1];
        array[length - i - 1] ^= array[i];
        array[i] ^= array[length - i - 1];
    }
    display(string, String.valueOf(array));
    return String.valueOf(array);
}
```
6. Using Stack

```java
import java.util.Stack;
public class ReverseStr {

    // Function to reverse a string in Java using a stack and character array
    public static String reverseString(String str) {
        // base case: if string is null or empty
        if (str == null || str.equals(""))
            return str;

        // create an empty stack of characters
        Stack < Character > stack = new Stack < Character > ();

        // push every character of the given string into the stack
        char[] ch = str.toCharArray();
        for (int i = 0; i < str.length(); i++)
            stack.push(ch[i]);

        // start from index 0
        int k = 0;

        // pop characters from the stack until it is empty
        while (!stack.isEmpty()) {
            // assign each popped character back to the character array
            ch[k++] = stack.pop();
        }

        // convert the character array into string and return it
        return String.copyValueOf(ch);
    }

    public static void main(String[] args) {
        String str = "javaguides";

        str = reverseString(str); // string is immutable

        System.out.println("Reverse of the given string is : " + str);
    }
}
```
Output
```
Reverse of the given string is : sediugavaj
```

From above 5 different approaches , prefer StringBuilder built-in reverse() method for better performance.
Please write comments if you find anything incorrect, or you want to share more information about the topic discussed above.
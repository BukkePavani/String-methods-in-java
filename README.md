# String-methods-in-java
Started String concepts with methods

public class Main{
    public static void main(String[] args){
        String s1="Hello";
        String s2=new String("World");
        String s3="hElo";
        String s4="java";
        System.out.println(s1.length());
        System.out.println(s1.concat(s2));
        System.out.println(s1.contains("H"));
        System.out.println(s1.equals(s2));
        System.out.println(s1.compareTo(s3));
        System.out.println(s1.equalsIgnoreCase(s2));
        System.out.println(s3.startsWith("He"));
        System.out.println(s3.charAt(1));
        System.out.println(s3.toUpperCase());
        System.out.println(s3.toCharArray());
        System.out.println(s1.toLowerCase());              // hello
        System.out.println(s4.trim());                     
        System.out.println(s1.substring(1,4));             // ell
        System.out.println(s1.indexOf('l'));               // first 
        System.out.println(s1.lastIndexOf('l'));           // last 
        System.out.println(s1.replace('l','x'));           // Hexxo
        System.out.println(s2.isEmpty());                  // false
        System.out.println("123".matches("\\d+"));         // true
        System.out.println(String.join("-", s1, s2));      // Hello
        System.out.println(s4.strip());                   
        System.out.println(s1.repeat(3));                 
        System.out.println(s1.endsWith("lo"));             // true
        String[] parts = s4.trim().split(" ");
        System.out.println(parts[0]);                      // Java

    }
}

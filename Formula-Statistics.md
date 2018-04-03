```java
            String lines;
            int words = 0;
            int chars = 0;

          while(in.hasNextLine())  {
        lines = in.nextLine();
        chars += line.length();
        words += new StringTokenizer(line, " ,").countTokens();
    }
```
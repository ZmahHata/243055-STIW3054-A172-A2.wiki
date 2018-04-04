```java
            String lines = null;
            int numLine =0;
            int words = 0;
            int chars = 0;

          while(in.hasNextLine())  {
        numLine++;
        lines = in.nextLine();
        chars += lines.length();
        words += new StringTokenizer(lines, " ,").countTokens();
    }
```
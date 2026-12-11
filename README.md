# java-oop-project
package wordcounter;

import java.util.Scanner;

public class WordCounter {

    public static void main(String[] args) {

        Scanner input = new Scanner(System.in);

        System.out.print("Enter a sentence: ");
        String sentence = input.nextLine();

        String text = sentence.trim();

        int words = 0;
        int spaces = 0;
        int vowels = 0;
        int consonants = 0;

        if (!text.isEmpty()) {
            words = text.split("\\s+").length;
        } 
        for (int i = 0; i < sentence.length(); i++) {

            char ch = sentence.charAt(i);

            if (ch == ' ') {
                spaces++;
            }

            if (Character.isLetter(ch)) {

                char lower = Character.toLowerCase(ch);

                if (lower == 'a' || lower == 'e' ||
                    lower == 'i' || lower == 'o' ||
                    lower == 'u') {

                    vowels++;

                } else {
                    consonants++;
                }
            }
        }

        System.out.println();
        System.out.println("Total Words: " + words);
        System.out.println("Total Characters: " + sentence.length());
        System.out.println("Total Spaces: " + spaces);
        System.out.println("Total Vowels: " + vowels);
        System.out.println("Total Consonants: " + consonants);

        input.close();
    }
}

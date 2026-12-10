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

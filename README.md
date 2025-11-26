import java.util.*;

public class NumberGuessingGame {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        Random rand = new Random();

        int totalScore = 0;
        char playAgain;

        do {
            int generatedNumber = rand.nextInt(100) + 1; // random number 1–100
            int attempts = 0;
            int maxAttempts = 7;
            int guess = 0;

            System.out.println("\n===== NUMBER GUESSING GAME =====");
            System.out.println("I have generated a number between 1 and 100.");
            System.out.println("You have " + maxAttempts + " attempts to guess it!");

            while (attempts < maxAttempts) {
                System.out.print("\nEnter your guess: ");
                guess = sc.nextInt();
                attempts++;

                if (guess == generatedNumber) {
                    System.out.println("🎉 Correct! You guessed the number in " + attempts + " attempts.");
                    int points = (maxAttempts - attempts + 1) * 10; // scoring
                    totalScore += points;
                    System.out.println("You earned " + points + " points!");
                    break;
                } else if (guess > generatedNumber) {
                    System.out.println("Too High! Try again.");
                } else {
                    System.out.println("Too Low! Try again.");
                }
            }

            if (guess != generatedNumber) {
                System.out.println("\n❌ Out of attempts!");
                System.out.println("The correct number was: " + generatedNumber);
            }

            System.out.println("\nYour Total Score: " + totalScore);

            System.out.print("\nDo you want to play another round? (y/n): ");
            playAgain = sc.next().charAt(0);

        } while (playAgain == 'y' || playAgain == 'Y');

        System.out.println("\nThank you for playing! Final Score: " + totalScore);
    }
}

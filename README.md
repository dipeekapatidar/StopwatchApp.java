import java.util.Scanner;

public class StopwatchApp {

    private long startTime;
    private long endTime;
    private boolean running;

    public void start() {
        startTime = System.currentTimeMillis();
        running = true;
        System.out.println("Stopwatch started...");
    }

    public void stop() {
        endTime = System.currentTimeMillis();
        running = false;
        System.out.println("Stopwatch stopped.");
    }

    public void reset() {
        startTime = 0;
        endTime = 0;
        running = false;
        System.out.println("Stopwatch reset.");
    }

    public void displayTime() {
        long elapsed;

        if (running) {
            elapsed = System.currentTimeMillis() - startTime;
        } else {
            elapsed = endTime - startTime;
        }

        long seconds = elapsed / 1000;
        long milliseconds = elapsed % 1000;

        System.out.println("Elapsed Time: " + seconds + " sec " + milliseconds + " ms");
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        StopwatchApp sw = new StopwatchApp();

        int choice;

        do {
            System.out.println("\n--- Stopwatch Menu ---");
            System.out.println("1. Start");
            System.out.println("2. Stop");
            System.out.println("3. Reset");
            System.out.println("4. Show Time");
            System.out.println("5. Exit");
            System.out.print("Enter choice: ");

            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    sw.start();
                    break;
                case 2:
                    sw.stop();
                    break;
                case 3:
                    sw.reset();
                    break;
                case 4:
                    sw.displayTime();
                    break;
                case 5:
                    System.out.println("Exiting...");
                    break;
                default:
                    System.out.println("Invalid choice!");
            }

        } while (choice != 5);
Added StopwatchApp.java
        sc.close();
    }
}

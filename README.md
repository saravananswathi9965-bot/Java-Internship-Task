# Java-Internship-Task
Java internship task for codealpha 
import java.util.ArrayList;
import java.util.Scanner;

class Student {
    String name;
    int[] marks;
    double average;

    Student(String name, int[] marks) {
        this.name = name;
        this.marks = marks;

        int total = 0;
        for (int mark : marks) {
            total += mark;
        }

        average = (double) total / marks.length;
    }
}

public class StudentGradeTracker {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);
        ArrayList<Student> students = new ArrayList<>();

        System.out.println("================================");
        System.out.println("     STUDENT GRADE TRACKER");
        System.out.println("================================");

        System.out.print("Enter number of students: ");
        int n = sc.nextInt();
        sc.nextLine();

        int subjects = 3;

        for (int i = 0; i < n; i++) {

            System.out.println("\nStudent " + (i + 1));

            System.out.print("Enter student name: ");
            String name = sc.nextLine();

            int[] marks = new int[subjects];

            for (int j = 0; j < subjects; j++) {
                System.out.print("Enter subject " + (j + 1) + " marks: ");
                marks[j] = sc.nextInt();
            }

            sc.nextLine();

            students.add(new Student(name, marks));
        }

        double totalAverage = 0;
        double highest = -1;
        double lowest = 101;

        String topper = "";
        String lowestStudent = "";

        System.out.println("\n========== STUDENT REPORT ==========");

        for (Student s : students) {

            System.out.println("\nName: " + s.name);
            System.out.println("Average: " + s.average);

            totalAverage += s.average;

            if (s.average > highest) {
                highest = s.average;
                topper = s.name;
            }

            if (s.average < lowest) {
                lowest = s.average;
                lowestStudent = s.name;
            }
        }

        System.out.println("\n========== CLASS SUMMARY ==========");

        System.out.println("Class Average: "
                + totalAverage / students.size());

        System.out.println("Highest Average: "
                + highest + " (" + topper + ")");

        System.out.println("Lowest Average: "
                + lowest + " (" + lowestStudent + ")");

        System.out.println("\nProject Completed Successfully!");

        sc.close();
    }
}

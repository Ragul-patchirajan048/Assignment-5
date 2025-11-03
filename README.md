 Book.java
class Book {
    private int id;
    private String title;
    private String author;
    private boolean available;

    public Book(int id, String title, String author) {
        this.id = id;
        this.title = title;
        this.author = author;
        this.available = true;
    }

    
    public int getId() { return id; }
    public String getTitle() { return title; }
    public String getAuthor() { return author; }
    public boolean isAvailable() { return available; }
    public void setAvailable(boolean available) { this.available = available; }
}


 LibraryView.java
class LibraryView {
    public void displayBookDetails(Book book) {
        System.out.println("\nBook ID: " + book.getId());
        System.out.println("Title  : " + book.getTitle());
        System.out.println("Author : " + book.getAuthor());
        System.out.println("Available: " + (book.isAvailable() ? "Yes" : "No"));
    }

    public void displayMessage(String message) {
        System.out.println(message);
    }
}


LibraryController.java
import java.util.*;

class LibraryController {
    private List<Book> books = new ArrayList<>();
    private LibraryView view;

    public LibraryController(LibraryView view) {
        this.view = view;
    }

    public void addBook(int id, String title, String author) {
        books.add(new Book(id, title, author));
        view.displayMessage("Book added successfully!");
    }

    public void displayAllBooks() {
        if (books.isEmpty()) {
            view.displayMessage("No books available.");
            return;
        }
        for (Book book : books) {
            view.displayBookDetails(book);
        }
    }

    public void searchBookByTitle(String title) {
        for (Book book : books) {
            if (book.getTitle().equalsIgnoreCase(title)) {
                view.displayBookDetails(book);
                return;
            }
        }
        view.displayMessage("Book not found!");
    }

    public void issueBook(int id) {
        for (Book book : books) {
            if (book.getId() == id) {
                if (book.isAvailable()) {
                    book.setAvailable(false);
                    view.displayMessage("Book issued successfully!");
                } else {
                    view.displayMessage("Book already issued!");
                }
                return;
            }
        }
        view.displayMessage("Book not found!");
    }

    public void returnBook(int id) {
        for (Book book : books) {
            if (book.getId() == id) {
                if (!book.isAvailable()) {
                    book.setAvailable(true);
                    view.displayMessage("Book returned successfully!");
                } else {
                    view.displayMessage("Book was not issued!");
                }
                return;
            }
        }
        view.displayMessage("Book not found!");
    }
}



LibraryManagementSystem.java
import java.util.Scanner;

public class LibraryManagementSystem {
    public static void main(String[] args) {
        LibraryView view = new LibraryView();
        LibraryController controller = new LibraryController(view);

        Scanner sc = new Scanner(System.in);
        int choice;

        do {
            System.out.println("\n=== Library Management System ===");
            System.out.println("1. Add Book");
            System.out.println("2. Display All Books");
            System.out.println("3. Search Book by Title");
            System.out.println("4. Issue Book");
            System.out.println("5. Return Book");
            System.out.println("6. Exit");
            System.out.print("Enter your choice: ");
            choice = sc.nextInt();
            sc.nextLine(); // consume newline

            switch (choice) {
                case 1:
                    System.out.print("Enter Book ID: ");
                    int id = sc.nextInt();
                    sc.nextLine();
                    System.out.print("Enter Book Title: ");
                    String title = sc.nextLine();
                    System.out.print("Enter Author Name: ");
                    String author = sc.nextLine();
                    controller.addBook(id, title, author);
                    break;

                case 2:
                    controller.displayAllBooks();
                    break;

                case 3:
                    System.out.print("Enter Book Title to Search: ");
                    String searchTitle = sc.nextLine();
                    controller.searchBookByTitle(searchTitle);
                    break;

                case 4:
                    System.out.print("Enter Book ID to Issue: ");
                    int issueId = sc.nextInt();
                    controller.issueBook(issueId);
                    break;

                case 5:
                    System.out.print("Enter Book ID to Return: ");
                    int returnId = sc.nextInt();
                    controller.returnBook(returnId);
                    break;

                case 6:
                    view.displayMessage("Exiting... Thank you!");
                    break;

                default:
                    view.displayMessage("Invalid choice! Please try again.");
            }

        } while (choice != 6);

        sc.close();
    }
}

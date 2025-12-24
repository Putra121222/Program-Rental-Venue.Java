import java.time.LocalDate;
import java.time.temporal.ChronoUnit;
import java.util.Scanner;
import java.util.List;
import java.util.ArrayList;


public class Main {

    static Scanner scanner = new Scanner(System.in);
    static VenueManager venueManager = new VenueManager();
    static BookingManager bookingManager = new BookingManager();

    public static void main(String[] args) {
        boolean run = true;

        while (run) {
            System.out.println("\n=== SISTEM SEWA VENUE ===");	
            System.out.println("1. Lihat Venue");
            System.out.println("2. Booking Venue");
            System.out.println("3. Lihat Booking");
            System.out.println("4. Keluar");
            System.out.print("Pilih menu: ");

            int menu = scanner.nextInt();
            scanner.nextLine();

            switch (menu) {
                case 1 -> showVenues();
                case 2 -> bookingVenue();
                case 3 -> showBookings();
                case 4 -> {
                    System.out.println("Program selesai.");
                    run = false;
                }
                default -> System.out.println("Menu tidak tersedia.");
            }
        }
    }

    // ================= MENU =================
    static void showVenues() {
        for (Venue v : venueManager.getVenues()) {
            System.out.println(v);
        }
    }

    static void bookingVenue() {
        showVenues();

        System.out.println("Pilih ID Venue: (V01/V02) ");
        String id = scanner.nextLine().toUpperCase();
        Venue venue = venueManager.getVenue(id);

        if (venue == null) {
            System.out.println("Venue tidak ditemukan.");
            return;
        }

        System.out.print("Nama Pemesan: ");
        String name = scanner.nextLine();

        System.out.print("Tanggal mulai (yyyy-mm-dd): ");
        LocalDate start = LocalDate.parse(scanner.nextLine());

        System.out.print("Tanggal selesai (yyyy-mm-dd): ");
        LocalDate end = LocalDate.parse(scanner.nextLine());

        long hari = ChronoUnit.DAYS.between(start, end) + 1;
        double total = hari * venue.pricePerDay;

        bookingManager.addBooking(
                new Booking(id, name, start, end, total)
        );

        System.out.println("Booking berhasil.");
        System.out.println("Total bayar: Rp " +
                String.format("%,.0f", total));
    }

    static void showBookings() {
        if (bookingManager.bookings.isEmpty()) {
            System.out.println("Belum ada booking.");
            return;
        }

        for (Booking b : bookingManager.bookings) {
            System.out.println(b);
        }
    }

    // ================= CLASS =================
    static class Venue {
        String id;
        String name;
        double pricePerDay;

        Venue(String id, String name, double pricePerDay) {
            this.id = id;
            this.name = name;
            this.pricePerDay = pricePerDay;
        }

        public String toString() {
            return id + " - " + name + " (Rp " +
                    String.format("%,.0f", pricePerDay) + "/hari)";
        }
    }

    static class Booking {
        String venueId;
        String customer;
        LocalDate start, end;
        double total;

        Booking(String venueId, String customer,
                LocalDate start, LocalDate end, double total) {
            this.venueId = venueId;
            this.customer = customer;
            this.start = start;
            this.end = end;
            this.total = total;
        }

        public String toString() {
            return customer + " | Venue " + venueId +
                    " | " + start + " s/d " + end +
                    " | Rp " + String.format("%,.0f", total);
        }
    }

    static class VenueManager {
        List<Venue> venues = new ArrayList<>();

        VenueManager() {
            venues.add(new Venue("V01", "Ballroom", 5000000));
            venues.add(new Venue("V02", "Meeting Room", 2000000));
        }

        List<Venue> getVenues() {
            return venues;
        }

        Venue getVenue(String id) {
            for (Venue v : venues) {
                if (v.id.equals(id)) return v;
            }
            return null;
        }
    }

    static class BookingManager {
        List<Booking> bookings = new ArrayList<>();

        void addBooking(Booking b) {
            bookings.add(b);
        }
    }
}

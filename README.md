import javax.swing.*;
import java.awt.*;
import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;

public class HotelManagementFrontend {

    // Main application window
    public static void main(String[] args) {
        // Run the GUI construction in the Event-Dispatching thread for thread safety
        SwingUtilities.invokeLater(new Runnable() {
            public void run() {
                createAndShowGUI();
            }
        });
    }

    private static void createAndShowGUI() {
        // 1. Create the main frame (Dashboard)
        JFrame frame = new JFrame("Hotel Management System - Dashboard");
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setSize(800, 600);
        frame.setLayout(new BorderLayout());

        // 2. Create a Menu Bar
        JMenuBar menuBar = new JMenuBar();
        JMenu manageMenu = new JMenu("Manage");
        JMenuItem bookRoomItem = new JMenuItem("Book Room");
        JMenuItem exitItem = new JMenuItem("Exit");

        manageMenu.add(bookRoomItem);
        manageMenu.addSeparator();
        manageMenu.add(exitItem);
        menuBar.add(manageMenu);
        frame.setJMenuBar(menuBar);

        // 3. Add a welcome label in the center
        JLabel welcomeLabel = new JLabel("Welcome to the Hotel Management System", SwingConstants.CENTER);
        welcomeLabel.setFont(new Font("Arial", Font.BOLD, 24));
        frame.add(welcomeLabel, BorderLayout.CENTER);

        // 4. Action Listeners for Menu Items
        exitItem.addActionListener(e -> System.exit(0));

        bookRoomItem.addActionListener(new ActionListener() {
            @Override
            public void actionPerformed(ActionEvent e) {
                openBookingForm(frame);
            }
        });

        // 5. Display the window
        frame.setLocationRelativeTo(null); // Center on screen
        frame.setVisible(true);
    }

    // Method to open the Booking Form Dialog
    private static void openBookingForm(JFrame parentFrame) {
        JDialog bookingDialog = new JDialog(parentFrame, "New Room Booking", true);
        bookingDialog.setSize(400, 300);
        bookingDialog.setLayout(new GridLayout(5, 2, 10, 10)); // 5 rows, 2 columns, with padding

        // Form Labels and Fields
        JLabel nameLabel = new JLabel(" Guest Name:");
        JTextField nameField = new JTextField();

        JLabel roomLabel = new JLabel(" Room Type:");
        String[] roomTypes = {"Single", "Double", "Suite", "Deluxe"};
        JComboBox<String> roomDropdown = new JComboBox<>(roomTypes);

        JLabel daysLabel = new JLabel(" Number of Days:");
        JTextField daysField = new JTextField();

        // Buttons
        JButton submitButton = new JButton("Submit Booking");
        JButton cancelButton = new JButton("Cancel");

        // Add components to the dialog
        bookingDialog.add(nameLabel);
        bookingDialog.add(nameField);
        bookingDialog.add(roomLabel);
        bookingDialog.add(roomDropdown);
        bookingDialog.add(daysLabel);
        bookingDialog.add(daysField);
        bookingDialog.add(new JLabel("")); // Empty cell for spacing
        bookingDialog.add(new JLabel("")); // Empty cell for spacing
        bookingDialog.add(submitButton);
        bookingDialog.add(cancelButton);

        // Button Actions
        cancelButton.addActionListener(e -> bookingDialog.dispose());

        submitButton.addActionListener(e -> {
            String guestName = nameField.getText();
            String room = (String) roomDropdown.getSelectedItem();
            
            if(guestName.isEmpty()) {
                JOptionPane.showMessageDialog(bookingDialog, "Please enter a guest name.", "Error", JOptionPane.ERROR_MESSAGE);
            } else {
                // In a full system, this is where you would send data to the backend/database
                JOptionPane.showMessageDialog(bookingDialog, "Booking Confirmed for " + guestName + " in a " + room + " room!", "Success", JOptionPane.INFORMATION_MESSAGE);
                bookingDialog.dispose();
            }
        });

        bookingDialog.setLocationRelativeTo(parentFrame);
        bookingDialog.setVisible(true);
    }
}

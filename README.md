# Code-alpha-_StudentGradeTracker

import java.awt.BorderLayout;
import java.awt.Color;
import java.awt.Cursor;
import java.awt.Dimension;
import java.awt.Font;
import java.awt.GridLayout;
import java.io.ByteArrayOutputStream;
import java.io.File;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.Locale;

import javax.swing.BorderFactory;
import javax.swing.JButton;
import javax.swing.JFileChooser;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JPanel;
import javax.swing.JScrollPane;
import javax.swing.JTable;
import javax.swing.JTextArea;
import javax.swing.JTextField;
import javax.swing.SwingConstants;
import javax.swing.SwingUtilities;
import javax.swing.table.DefaultTableModel;

public class StudentGradeTracker extends JFrame {

    private JTextField nameField, rollField, marksField;
    private JTable table;
    private DefaultTableModel model;
    private final ArrayList<Student> students = new ArrayList<>();

    private JLabel totalLabel, avgLabel, highLabel, lowLabel;

    private final Color navy = new Color(12, 29, 65);
    private final Color blue = new Color(20, 75, 160);
    private final Color lightBlue = new Color(35, 110, 220);

    private static class Student {
        String name, roll;
        double marks;

        Student(String name, String roll, double marks) {
            this.name = name;
            this.roll = roll;
            this.marks = marks;
        }

        String grade() {
            if (marks >= 90) return "A+";
            if (marks >= 80) return "A";
            if (marks >= 70) return "B";
            if (marks >= 60) return "C";
            if (marks >= 50) return "D";
            return "F";
        }

        String status() {
            return marks >= 40 ? "Pass" : "Fail";
        }
    }

    public StudentGradeTracker() {
        setTitle("Student Grade Tracker");
        setSize(1150, 720);
        setMinimumSize(new Dimension(900, 600));
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);
        setLayout(new BorderLayout(10, 10));
        getContentPane().setBackground(navy);

        // Header
        JPanel header = new JPanel(new BorderLayout());
        header.setBackground(blue);
        header.setBorder(BorderFactory.createEmptyBorder(20, 25, 20, 25));

        JLabel title = new JLabel("STUDENT GRADE TRACKER");
        title.setFont(new Font("Arial", Font.BOLD, 28));
        title.setForeground(Color.WHITE);

        JLabel subtitle = new JLabel("Manage  |  Analyze  |  Track Performance");
        subtitle.setForeground(Color.WHITE);
        subtitle.setFont(new Font("Arial", Font.ITALIC, 15));

        JPanel titlePanel = new JPanel(new GridLayout(2, 1));
        titlePanel.setOpaque(false);
        titlePanel.add(title);
        titlePanel.add(subtitle);
        header.add(titlePanel, BorderLayout.WEST);
        add(header, BorderLayout.NORTH);

        // Student form
        JPanel form = new JPanel(new GridLayout(0, 1, 5, 8));
        form.setBackground(new Color(22, 48, 92));
        form.setPreferredSize(new Dimension(270, 400));
        form.setBorder(BorderFactory.createTitledBorder(
                BorderFactory.createLineBorder(lightBlue, 2),
                "Student Details", 0, 0,
                new Font("Arial", Font.BOLD, 18), Color.WHITE));

        nameField = createField("Enter Student Name");
        rollField = createField("Enter Roll Number");
        marksField = createField("Enter Marks (0-100)");

        form.add(createLabel("Student Name"));
        form.add(nameField);
        form.add(createLabel("Roll Number"));
        form.add(rollField);
        form.add(createLabel("Marks (0-100)"));
        form.add(marksField);

        JButton addBtn = createButton("Add Student", new Color(20, 170, 85));
        JButton updateBtn = createButton("Update Student", lightBlue);
        JButton deleteBtn = createButton("Delete Student", new Color(210, 50, 55));
        JButton clearBtn = createButton("Clear Fields", new Color(110, 65, 190));

        form.add(addBtn);
        form.add(updateBtn);
        form.add(deleteBtn);
        form.add(clearBtn);

        // Student table
        String[] columns = {"S.No", "Name", "Roll No", "Marks", "Grade", "Status"};
        model = new DefaultTableModel(columns, 0) {
            @Override
            public boolean isCellEditable(int row, int column) {
                return false;
            }
        };

        table = new JTable(model);
        table.setRowHeight(32);
        table.setFont(new Font("Arial", Font.PLAIN, 14));
        table.setSelectionBackground(lightBlue);
        table.setSelectionForeground(Color.WHITE);
        table.setGridColor(new Color(190, 200, 215));
        table.getTableHeader().setBackground(blue);
        table.getTableHeader().setForeground(Color.WHITE);
        table.getTableHeader().setFont(new Font("Arial", Font.BOLD, 14));
        table.getTableHeader().setPreferredSize(new Dimension(100, 38));

        JScrollPane scroll = new JScrollPane(table);
        scroll.setBorder(BorderFactory.createLineBorder(lightBlue, 2));

        JPanel tablePanel = new JPanel(new BorderLayout(5, 10));
        tablePanel.setBackground(navy);
        JLabel recordsTitle = new JLabel("STUDENT RECORDS");
        recordsTitle.setFont(new Font("Arial", Font.BOLD, 20));
        recordsTitle.setForeground(Color.WHITE);
        tablePanel.add(recordsTitle, BorderLayout.NORTH);
        tablePanel.add(scroll, BorderLayout.CENTER);

        JPanel mainPanel = new JPanel(new BorderLayout(12, 12));
        mainPanel.setBackground(navy);
        mainPanel.setBorder(BorderFactory.createEmptyBorder(5, 15, 5, 15));
        mainPanel.add(form, BorderLayout.WEST);
        mainPanel.add(tablePanel, BorderLayout.CENTER);

        // Statistics cards
        JPanel stats = new JPanel(new GridLayout(1, 4, 12, 0));
        stats.setBackground(navy);
        stats.setPreferredSize(new Dimension(100, 100));

        totalLabel = createStat("Total Students", "0");
        avgLabel = createStat("Average Marks", "0");
        highLabel = createStat("Highest Marks", "0");
        lowLabel = createStat("Lowest Marks", "0");
        stats.add(totalLabel);
        stats.add(avgLabel);
        stats.add(highLabel);
        stats.add(lowLabel);

        JButton reportBtn = createButton("View Summary", new Color(20, 110, 180));
        JButton pdfBtn = createButton("Export PDF", new Color(190, 55, 65));
        JButton csvBtn = createButton("Export CSV", new Color(20, 145, 85));

        JPanel exportPanel = new JPanel(new GridLayout(1, 3, 10, 0));
        exportPanel.setBackground(navy);
        exportPanel.add(reportBtn);
        exportPanel.add(pdfBtn);
        exportPanel.add(csvBtn);

        JPanel bottom = new JPanel(new BorderLayout(0, 10));
        bottom.setBackground(navy);
        bottom.setBorder(BorderFactory.createEmptyBorder(5, 15, 15, 15));
        bottom.add(stats, BorderLayout.CENTER);
        bottom.add(exportPanel, BorderLayout.SOUTH);

        JPanel center = new JPanel(new BorderLayout(0, 8));
        center.setBackground(navy);
        center.add(mainPanel, BorderLayout.CENTER);
        center.add(bottom, BorderLayout.SOUTH);
        add(center, BorderLayout.CENTER);

        // Button actions
        addBtn.addActionListener(e -> addStudent());
        updateBtn.addActionListener(e -> updateStudent());
        deleteBtn.addActionListener(e -> deleteStudent());
        clearBtn.addActionListener(e -> clearFields());
        reportBtn.addActionListener(e -> generateReport());
        pdfBtn.addActionListener(e -> exportPDF());
        csvBtn.addActionListener(e -> exportCSV());

        table.getSelectionModel().addListSelectionListener(e -> {
            if (!e.getValueIsAdjusting()) {
                int row = table.getSelectedRow();
                if (row >= 0 && row < students.size()) {
                    Student s = students.get(row);
                    nameField.setText(s.name);
                    rollField.setText(s.roll);
                    marksField.setText(String.valueOf(s.marks));
                }
            }
        });

        setVisible(true);
    }

    private JTextField createField(String placeholder) {
        JTextField field = new JTextField();
        field.setFont(new Font("Arial", Font.PLAIN, 15));
        field.setToolTipText(placeholder);
        return field;
    }

    private JLabel createLabel(String text) {
        JLabel label = new JLabel(text);
        label.setForeground(Color.WHITE);
        label.setFont(new Font("Arial", Font.BOLD, 14));
        return label;
    }

    private JButton createButton(String text, Color color) {
        JButton button = new JButton(text);
        button.setBackground(color);
        button.setForeground(Color.WHITE);
        button.setFont(new Font("Arial", Font.BOLD, 14));
        button.setFocusPainted(false);
        button.setCursor(new Cursor(Cursor.HAND_CURSOR));
        return button;
    }

    private JLabel createStat(String title, String value) {
        JLabel label = new JLabel("<html><center>" + title + "<br><br>"
                + "<font size='6' color='#4DA6FF'>" + value
                + "</font></center></html>", SwingConstants.CENTER);
        label.setOpaque(true);
        label.setBackground(new Color(25, 52, 100));
        label.setForeground(Color.WHITE);
        label.setFont(new Font("Arial", Font.BOLD, 15));
        label.setBorder(BorderFactory.createLineBorder(lightBlue, 2));
        return label;
    }

    private boolean hasValidName(String name) {
        return name != null && name.matches("[\\p{L} .'-]+");
    }

    private void addStudent() {
        String name = nameField.getText().trim();
        String roll = rollField.getText().trim();
        String marksText = marksField.getText().trim();

        if (name.isEmpty() || roll.isEmpty() || marksText.isEmpty()) {
            JOptionPane.showMessageDialog(this, "Please enter all student details!");
            return;
        }
        if (!hasValidName(name)) {
            JOptionPane.showMessageDialog(this, "Please enter a valid student name!");
            return;
        }

        try {
            double marks = Double.parseDouble(marksText);
            if (!Double.isFinite(marks) || marks < 0 || marks > 100) {
                JOptionPane.showMessageDialog(this, "Marks must be between 0 and 100!");
                return;
            }
            for (Student s : students) {
                if (s.roll.equalsIgnoreCase(roll)) {
                    JOptionPane.showMessageDialog(this, "Roll number already exists!");
                    return;
                }
            }
            students.add(new Student(name, roll, marks));
            refreshTable();
            clearFields();
            JOptionPane.showMessageDialog(this, "Student added successfully!");
        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Please enter valid numeric marks!");
        }
    }

    private void updateStudent() {
        int row = table.getSelectedRow();
        if (row < 0) {
            JOptionPane.showMessageDialog(this, "Select a student from the table!");
            return;
        }

        String name = nameField.getText().trim();
        String roll = rollField.getText().trim();
        String marksText = marksField.getText().trim();
        if (name.isEmpty() || roll.isEmpty() || marksText.isEmpty() || !hasValidName(name)) {
            JOptionPane.showMessageDialog(this, "Enter valid student details!");
            return;
        }

        try {
            double marks = Double.parseDouble(marksText);
            if (!Double.isFinite(marks) || marks < 0 || marks > 100) {
                JOptionPane.showMessageDialog(this, "Marks must be between 0 and 100!");
                return;
            }
            for (int i = 0; i < students.size(); i++) {
                if (i != row && students.get(i).roll.equalsIgnoreCase(roll)) {
                    JOptionPane.showMessageDialog(this, "Roll number already exists!");
                    return;
                }
            }
            Student student = students.get(row);
            student.name = name;
            student.roll = roll;
            student.marks = marks;
            refreshTable();
            clearFields();
            JOptionPane.showMessageDialog(this, "Student updated successfully!");
        } catch (NumberFormatException ex) {
            JOptionPane.showMessageDialog(this, "Enter valid numeric marks!");
        }
    }

    private void deleteStudent() {
        int row = table.getSelectedRow();
        if (row < 0) {
            JOptionPane.showMessageDialog(this, "Please select a student!");
            return;
        }
        int confirm = JOptionPane.showConfirmDialog(this,
                "Are you sure you want to delete this student?",
                "Confirm Delete", JOptionPane.YES_NO_OPTION);
        if (confirm == JOptionPane.YES_OPTION) {
            students.remove(row);
            refreshTable();
            clearFields();
        }
    }

    private void clearFields() {
        nameField.setText("");
        rollField.setText("");
        marksField.setText("");
        table.clearSelection();
    }

    private void refreshTable() {
        model.setRowCount(0);
        int i = 1;
        for (Student s : students) {
            model.addRow(new Object[]{i++, s.name, s.roll, s.marks,
                    s.grade(), s.status()});
        }
        updateStatistics();
    }

    private void updateStatistics() {
        int count = students.size();
        if (count == 0) {
            setStatText(totalLabel, "Total Students", "0");
            setStatText(avgLabel, "Average Marks", "0");
            setStatText(highLabel, "Highest Marks", "0");
            setStatText(lowLabel, "Lowest Marks", "0");
            return;
        }

        double total = 0;
        double high = students.get(0).marks;
        double low = students.get(0).marks;

        for (Student s : students) {
            total += s.marks;
            high = Math.max(high, s.marks);
            low = Math.min(low, s.marks);
        }

        setStatText(totalLabel, "Total Students", String.valueOf(count));
        setStatText(avgLabel, "Average Marks",
                String.format(Locale.US, "%.2f", total / count));
        setStatText(highLabel, "Highest Marks", String.valueOf(high));
        setStatText(lowLabel, "Lowest Marks", String.valueOf(low));
    }

    private void setStatText(JLabel label, String title, String value) {
        label.setText("<html><center>" + title + "<br><br><font size='6' color='#4DA6FF'>"
                + value + "</font></center></html>");
    }

    private double getAverage() {
        double total = 0;
        for (Student s : students) total += s.marks;
        return students.isEmpty() ? 0 : total / students.size();
    }

    private double getHighest() {
        double value = 0;
        for (Student s : students) value = Math.max(value, s.marks);
        return value;
    }

    private double getLowest() {
        if (students.isEmpty()) return 0;
        double value = 100;
        for (Student s : students) value = Math.min(value, s.marks);
        return value;
    }

    private void generateReport() {
        if (students.isEmpty()) {
            JOptionPane.showMessageDialog(this, "No student records available!");
            return;
        }

        StringBuilder report = new StringBuilder("===== STUDENT SUMMARY REPORT =====\n\n");

        for (Student s : students) {
            report.append("Name: ").append(s.name)
                    .append(" | Roll: ").append(s.roll)
                    .append(" | Marks: ").append(s.marks)
                    .append(" | Grade: ").append(s.grade())
                    .append(" | Status: ").append(s.status())
                    .append('\n');
        }

        report.append("\nTotal Students: ").append(students.size());
        report.append("\nAverage Marks: ").append(
                String.format(Locale.US, "%.2f", getAverage()));
        report.append("\nHighest Marks: ").append(getHighest());
        report.append("\nLowest Marks: ").append(getLowest());

        JTextArea area = new JTextArea(report.toString(), 18, 55);
        area.setEditable(false);
        area.setFont(new Font(Font.MONOSPACED, Font.PLAIN, 13));

        JOptionPane.showMessageDialog(this, new JScrollPane(area),
                "Summary Report", JOptionPane.INFORMATION_MESSAGE);
    }

    private void exportCSV() {
        if (students.isEmpty()) {
            JOptionPane.showMessageDialog(this, "No student records available!");
            return;
        }

        JFileChooser chooser = new JFileChooser();
        chooser.setDialogTitle("Save Student Report as CSV");
        chooser.setSelectedFile(new File("Student_Report.csv"));
        if (chooser.showSaveDialog(this) != JFileChooser.APPROVE_OPTION) return;

        Path path = addExtension(chooser.getSelectedFile().toPath(), ".csv");

        StringBuilder csv = new StringBuilder();
        csv.append("Student Grade Tracker Summary Report\r\n");
        csv.append("Total Students,").append(students.size()).append("\r\n");
        csv.append("Average Marks,").append(
                String.format(Locale.US, "%.2f", getAverage())).append("\r\n");
        csv.append("Highest Marks,").append(getHighest()).append("\r\n");
        csv.append("Lowest Marks,").append(getLowest()).append("\r\n\r\n");
        csv.append("S.No,Name,Roll Number,Marks,Grade,Status\r\n");

        int i = 1;
        for (Student s : students) {
            csv.append(i++).append(',')
                    .append(csvValue(s.name)).append(',')
                    .append(csvValue(s.roll)).append(',')
                    .append(s.marks).append(',')
                    .append(s.grade()).append(',')
                    .append(s.status()).append("\r\n");
        }

        try {
            Files.writeString(path, "\uFEFF" + csv, StandardCharsets.UTF_8);
            JOptionPane.showMessageDialog(this,
                    "CSV report saved successfully at:\n" + path,
                    "Export Successful", JOptionPane.INFORMATION_MESSAGE);
        } catch (IOException ex) {
            showExportError("CSV", ex);
        }
    }

    private String csvValue(String value) {
        return "\"" + value.replace("\"", "\"\"") + "\"";
    }

    /*
     * PDF export without external libraries.
     * Creates a basic multi-page PDF using the built-in Helvetica font.
     */
    private void exportPDF() {
        if (students.isEmpty()) {
            JOptionPane.showMessageDialog(this, "No student records available!");
            return;
        }

        JFileChooser chooser = new JFileChooser();
        chooser.setDialogTitle("Save Student Report as PDF");
        chooser.setSelectedFile(new File("Student_Report.pdf"));
        if (chooser.showSaveDialog(this) != JFileChooser.APPROVE_OPTION) return;

        Path path = addExtension(chooser.getSelectedFile().toPath(), ".pdf");

        try {
            ArrayList<String> lines = new ArrayList<>();

            lines.add("STUDENT GRADE TRACKER");
            lines.add("STUDENT SUMMARY REPORT");
            lines.add("Generated from Student Grade Tracker");
            lines.add("");
            lines.add("SUMMARY");
            lines.add("Total Students: " + students.size());
            lines.add("Average Marks: " +
                    String.format(Locale.US, "%.2f", getAverage()));
            lines.add("Highest Marks: " + getHighest());
            lines.add("Lowest Marks: " + getLowest());
            lines.add("");
            lines.add("STUDENT DETAILS");
            lines.add("------------------------------------------------------------");

            for (Student s : students) {
                lines.add("Name: " + s.name);
                lines.add("Roll Number: " + s.roll);
                lines.add("Marks: " + s.marks + "    Grade: " + s.grade()
                        + "    Status: " + s.status());
                lines.add("------------------------------------------------------------");
            }

            Files.write(path, createPdfBytes(lines));

            JOptionPane.showMessageDialog(this,
                    "PDF report saved successfully at:\n" + path,
                    "Export Successful", JOptionPane.INFORMATION_MESSAGE);

        } catch (IOException ex) {
            showExportError("PDF", ex);
        }
    }

    private byte[] createPdfBytes(ArrayList<String> lines) throws IOException {
        final int linesPerPage = 45;
        int pageCount = Math.max(1, (lines.size() + linesPerPage - 1) / linesPerPage);
        int objectCount = 3 + pageCount * 2;

        String[] objects = new String[objectCount + 1];

        objects[1] = "<< /Type /Catalog /Pages 2 0 R >>";

        StringBuilder kids = new StringBuilder();
        for (int i = 0; i < pageCount; i++) {
            int pageObjectId = 4 + (i * 2);
            kids.append(pageObjectId).append(" 0 R ");
        }

        objects[2] = "<< /Type /Pages /Kids [" + kids + "] /Count "
                + pageCount + " >>";

        objects[3] = "<< /Type /Font /Subtype /Type1 /BaseFont /Helvetica "
                + "/Encoding /WinAnsiEncoding >>";

        for (int pageIndex = 0; pageIndex < pageCount; pageIndex++) {
            int pageObjectId = 4 + (pageIndex * 2);
            int contentObjectId = pageObjectId + 1;

            StringBuilder stream = new StringBuilder();
            stream.append("BT\n/F1 10 Tf\n");

            int start = pageIndex * linesPerPage;
            int end = Math.min(start + linesPerPage, lines.size());
            float y = 790;

            for (int lineIndex = start; lineIndex < end; lineIndex++) {
                String safe = pdfSafeText(lines.get(lineIndex));
                String escaped = safe.replace("\\", "\\\\")
                        .replace("(", "\\(")
                        .replace(")", "\\)");

                stream.append("1 0 0 1 50 ").append(y)
                        .append(" Tm\n(").append(escaped).append(") Tj\n");
                y -= 16;
            }

            stream.append("ET\n");

            byte[] streamBytes = stream.toString()
                    .getBytes(StandardCharsets.ISO_8859_1);

            objects[pageObjectId] =
                    "<< /Type /Page /Parent 2 0 R /MediaBox [0 0 595 842] "
                    + "/Resources << /Font << /F1 3 0 R >> >> /Contents "
                    + contentObjectId + " 0 R >>";

            objects[contentObjectId] =
                    "<< /Length " + streamBytes.length + " >>\nstream\n"
                    + stream + "endstream";
        }

        ByteArrayOutputStream output = new ByteArrayOutputStream();
        writePdf(output, "%PDF-1.4\n");

        long[] offsets = new long[objectCount + 1];

        for (int i = 1; i <= objectCount; i++) {
            offsets[i] = output.size();
            writePdf(output, i + " 0 obj\n");
            writePdf(output, objects[i]);
            writePdf(output, "\nendobj\n");
        }

        long xrefOffset = output.size();

        writePdf(output, "xref\n0 " + (objectCount + 1) + "\n");
        writePdf(output, "0000000000 65535 f \n");

        for (int i = 1; i <= objectCount; i++) {
            writePdf(output, String.format(Locale.US,
                    "%010d 00000 n \n", offsets[i]));
        }

        writePdf(output, "trailer\n<< /Size " + (objectCount + 1)
                + " /Root 1 0 R >>\n");
        writePdf(output, "startxref\n" + xrefOffset + "\n%%EOF");

        return output.toByteArray();
    }

    private String pdfSafeText(String value) {
        StringBuilder safe = new StringBuilder();

        for (int i = 0; i < value.length(); i++) {
            char c = value.charAt(i);
            safe.append(c >= 32 && c <= 126 ? c : '?');
        }

        return safe.toString();
    }

    private void writePdf(ByteArrayOutputStream output, String text)
            throws IOException {
        output.write(text.getBytes(StandardCharsets.ISO_8859_1));
    }

    private Path addExtension(Path path, String extension) {
        String fileName = path.getFileName().toString();

        if (!fileName.toLowerCase(Locale.ROOT).endsWith(extension)) {
            return path.resolveSibling(fileName + extension);
        }

        return path;
    }

    private void showExportError(String type, IOException ex) {
        JOptionPane.showMessageDialog(this,
                type + " export failed:\n" + ex.getMessage(),
                "Export Error", JOptionPane.ERROR_MESSAGE);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(StudentGradeTracker::new);
    }
}
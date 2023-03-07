import java.sql.*;

public class StoredProcComparator {
    private Connection conn;

    public StoredProcComparator(String url, String username, String password) throws SQLException {
        conn = DriverManager.getConnection(url, username, password);
    }

    public boolean compareStoredProcs(String proc1, String proc2) throws SQLException {
        PreparedStatement stmt1 = null;
        PreparedStatement stmt2 = null;
        ResultSet rs1 = null;
        ResultSet rs2 = null;

        try {
            // Prepare the first stored procedure
            stmt1 = conn.prepareStatement("{ call " + proc1 + " }");
            rs1 = stmt1.executeQuery();

            // Prepare the second stored procedure
            stmt2 = conn.prepareStatement("{ call " + proc2 + " }");
            rs2 = stmt2.executeQuery();

            // Compare the two ResultSet objects
            boolean areEqual = rs1.equals(rs2);

            return areEqual;
        } finally {
            // Close the ResultSet, PreparedStatement, and Connection objects
            try { if (rs1 != null) rs1.close(); } catch (Exception e) {};
            try { if (rs2 != null) rs2.close(); } catch (Exception e) {};
            try { if (stmt1 != null) stmt1.close(); } catch (Exception e) {};
            try { if (stmt2 != null) stmt2.close(); } catch (Exception e) {};
        }
    }

    public void closeConnection() throws SQLException {
        if (conn != null) {
            conn.close();
        }
    }
}

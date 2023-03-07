import java.io.FileInputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import org.apache.poi.ss.usermodel.Cell;
import org.apache.poi.ss.usermodel.Row;
import org.apache.poi.ss.usermodel.Sheet;
import org.apache.poi.ss.usermodel.WorkbookFactory;

public class ExcelComparator {
    public static void main(String[] args) throws IOException {
        String file1Path = "file1.xlsx";
        String file2Path = "file2.xlsx";
        
        try (FileInputStream file1Stream = new FileInputStream(file1Path);
             FileInputStream file2Stream = new FileInputStream(file2Path)) {
             
            var workbook1 = WorkbookFactory.create(file1Stream);
            var workbook2 = WorkbookFactory.create(file2Stream);
            
            // Compare sheets
            for (int i = 0; i < workbook1.getNumberOfSheets(); i++) {
                Sheet sheet1 = workbook1.getSheetAt(i);
                Sheet sheet2 = workbook2.getSheetAt(i);

                List<String> differences = compareSheets(sheet1, sheet2);
                if (!differences.isEmpty()) {
                    System.out.println("Sheet " + sheet1.getSheetName() + " has differences:");
                    differences.forEach(System.out::println);
                }
            }
        }
    }
    
    private static List<String> compareSheets(Sheet sheet1, Sheet sheet2) {
        List<String> differences = new ArrayList<>();
        
        // Compare rows
        int rowCount = Math.max(sheet1.getLastRowNum(), sheet2.getLastRowNum());
        for (int i = 0; i <= rowCount; i++) {
            Row row1 = sheet1.getRow(i);
            Row row2 = sheet2.getRow(i);
            
            if (row1 == null || row2 == null) {
                if (row1 != row2) {
                    differences.add("Row " + (i+1) + " is missing in one of the sheets");
                }
                continue;
            }
            
            // Compare cells
            int cellCount = Math.max(row1.getLastCellNum(), row2.getLastCellNum());
            for (int j = 0; j < cellCount; j++) {
                Cell cell1 = row1.getCell(j);
                Cell cell2 = row2.getCell(j);
                
                if (cell1 == null || cell2 == null) {
                    if (cell1 != cell2) {
                        differences.add("Cell " + getCellAddress(i, j) + " is missing in one of the sheets");
                    }
                    continue;
                }
                
                if (!cell1.equals(cell2)) {
                    differences.add("Cell " + getCellAddress(i, j) + " has different values: " + cell1 + " vs " + cell2);
                }
            }
        }
        
        return differences;
    }
    
    private static String getCellAddress(int row, int col) {
        return Character.toString((char)('A' + col)) + (row + 1);
    }
}

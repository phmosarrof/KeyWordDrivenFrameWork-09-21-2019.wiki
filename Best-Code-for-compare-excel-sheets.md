import java.io.FileInputStream;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

import org.apache.poi.ss.usermodel.Cell;
import org.apache.poi.ss.usermodel.Row;
import org.apache.poi.ss.usermodel.Sheet;
import org.apache.poi.ss.usermodel.Workbook;
import org.apache.poi.ss.usermodel.WorkbookFactory;

public class ExcelComparator {
    public static void main(String[] args) throws IOException {
        String file1Path = "file1.xlsx";
        String file2Path = "file2.xlsx";
        
        try (FileInputStream file1Stream = new FileInputStream(file1Path);
             FileInputStream file2Stream = new FileInputStream(file2Path)) {
             
            Workbook workbook1 = WorkbookFactory.create(file1Stream);
            Workbook workbook2 = WorkbookFactory.create(file2Stream);
            
            // Compare sheets
            for (int i = 0; i < workbook1.getNumberOfSheets(); i++) {
                Sheet sheet1 = workbook1.getSheetAt(i);
                Sheet sheet2 = workbook2.getSheetAt(i);
                List<String> differences = compareSheets(sheet1, sheet2);
                
                if (!differences.isEmpty()) {
                    System.out.println("Differences in Sheet " + sheet1.getSheetName() + ": ");
                    differences.forEach(System.out::println);
                }
            }
        }
    }
    
    private static List<String> compareSheets(Sheet sheet1, Sheet sheet2) {
        List<String> differences = new ArrayList<>();
        int maxRows = Math.max(sheet1.getLastRowNum(), sheet2.getLastRowNum());
        
        for (int r = 0; r <= maxRows; r++) {
            Row row1 = sheet1.getRow(r);
            Row row2 = sheet2.getRow(r);
            int maxCols = Math.max(row1 == null ? 0 : row1.getLastCellNum(), row2 == null ? 0 : row2.getLastCellNum());
            
            for (int c = 0; c <= maxCols; c++) {
                Cell cell1 = row1 == null ? null : row1.getCell(c);
                Cell cell2 = row2 == null ? null : row2.getCell(c);
                
                if (!areEqual(cell1, cell2)) {
                    differences.add("Cell " + formatCellAddress(r, c) + " - Value1: " + getCellValue(cell1) + ", Value2: " + getCellValue(cell2));
                }
            }
        }
        return differences;
    }
    
    private static String getCellValue(Cell cell) {
        return cell == null ? "" : cell.toString();
    }
    
    private static boolean areEqual(Cell cell1, Cell cell2) {
        if (cell1 == null && cell2 == null) {
            return true;
        }
        if (cell1 == null || cell2 == null) {
            return false;
        }
        return cell1.getCellType() == cell2.getCellType() && cell1.toString().equals(cell2.toString());
    }
    
    private static String formatCellAddress(int row, int col) {
        return String.format("%s%d", getColName(col), row + 1);
    }
    
    private static String getColName(int col) {
        StringBuilder sb = new StringBuilder();
        while (col >= 0) {
            int m = col % 26;
            sb.append((char)('A' + m));
            col = (col - m) / 26 - 1;
        }
        return sb.reverse().toString();
    }
}

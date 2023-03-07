File file1 = new File("file1.xlsx");
File file2 = new File("file2.xlsx");

Workbook workbook1 = WorkbookFactory.create(file1);
Workbook workbook2 = WorkbookFactory.create(file2);

for (int i = 0; i < workbook1.getNumberOfSheets(); i++) {
    Sheet sheet1 = workbook1.getSheetAt(i);
    Sheet sheet2 = workbook2.getSheetAt(i);

    for (int j = 0; j <= sheet1.getLastRowNum(); j++) {
        Row row1 = sheet1.getRow(j);
        Row row2 = sheet2.getRow(j);

        for (int k = 0; k < row1.getLastCellNum(); k++) {
            Cell cell1 = row1.getCell(k);
            Cell cell2 = row2.getCell(k);

            if (cell1 != null && cell2 != null && !cell1.equals(cell2)) {
                // Cells have different values
            }
        }
    }
}

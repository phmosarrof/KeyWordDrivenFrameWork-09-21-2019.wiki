package dataDriven.excelDataProvider;

import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.IOException;

import org.apache.poi.ss.usermodel.DataFormatter;
import org.apache.poi.xssf.usermodel.XSSFCell;
import org.apache.poi.xssf.usermodel.XSSFRow;
import org.apache.poi.xssf.usermodel.XSSFSheet;
import org.apache.poi.xssf.usermodel.XSSFWorkbook;
import org.testng.annotations.DataProvider;
import org.testng.annotations.Test;

public class dataProvide {

	static XSSFCell cell;
	DataFormatter formatter = new DataFormatter();

	@Test(dataProvider = "driveTest")
	public void testCaseData(String Serial, String Name, String location, String Status) {

		// System.out.println("Name : "+Name + " | Location " + location + "| Serial --"
		// +Serial +"|" +Status);
		System.out.println(Status);
	}

	@DataProvider(name = "driveTest")
	public Object[][] getData() throws IOException {
		int i = 0;
   		FileInputStream fis = new FileInputStream(
				"C:\\Users\\Mosarrof Hossain\\workspace\\excelDataProvider\\data\\data.xlsx");
		XSSFWorkbook wb = new XSSFWorkbook(fis);
		XSSFSheet sheet = wb.getSheetAt(i);
		int rowCount = sheet.getPhysicalNumberOfRows();
		XSSFRow row = sheet.getRow(i);
		int colCount = row.getLastCellNum();

		Object data[][] = new Object[rowCount - 1][colCount];

		for (int k = 0; k < rowCount - 1; k++) {

			row = sheet.getRow(i + 1);

			for (int j = 0; j < colCount; j++) {

				cell = row.getCell(j);

				data[i][j] = formatter.formatCellValue(cell);

			}
		}
		return data;

	}

}

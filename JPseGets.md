> Technology:
* Spring Boot
* Hibernate (For Future Functionality)
* JPA (For Future Functionality)
* HSQL (For Future Functionality)
* Pdfbox
* Maven

> Main Class:
* DchartistJPseGetsApplication

> Configuration Files
* /Dchartist-JPseGets/src/main/resources/RunPdfExporterToCsv.properties

> Configuration Definition
* logs_folder=/DChartist-GIT-Wksp/JPseGets/logs - Logs file location
* output_folder=/DChartist-GIT-Wksp/JPseGets/output - Output file location
* pdf_to_text_output_folder=/DChartist-GIT-Wksp/JPseGets/files - Csv file location, converted from pdf files
* pdf_to_text_input_folder=/DChartist-GIT-Wksp/JPseGets/files2018 - Pdf files location
* pdfCompletedList_filename=/DChartist-GIT-Wksp/JPseGets/pdfCompletedList.txt -  Text file that will cache which files is processed , no need to remove those file from input location
* ext_filename_log=.log - File extension for log files
* ext_filename_csv=.csv - File extension for text file

> Output file specification version 1
* tradingDate
* name
* symbol
* bid
* ask
* open
* high
* low;
* close
* volume
* value

>Methods that deals with formating sequence
* Trade.toString()
* Trade.HeaderToArray(TradeConfiguration tc)



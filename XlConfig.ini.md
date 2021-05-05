# Konfigurationsdatei XlConfig.ini
Das Verhalten des Programms kann mit der Konfigurationsdatei XlConfig.ini beeinflusst werden. Die Datei wird nicht als echte INI-Datei gelesen, d.h. Leerzeilen oder Zeilen die mit [ oder  ; starten werden ignoriert. Der Schlüssel bei den Paaren Schlüssel=Wert muss daher eindeutig sein.
Beim ersten Start der Anwendung wird ggf. die Datei XlConfig.ini mit diesen Standardwerten erzeugt:

***

> [öäü System.Text.UTF8Encoding]
> [Allgemein]
> ;DebugWord=0
> ;WaitToClose=20
> ;WaitForScripts=10
> ;StartTaskIntervallMinutes=15
> ;;DataSource=SERVER2016HS

> [InTouch]
> ;InTouchDiscFlag=XlLogUse
> ;InTouchDiscAlarm=XlLogAlarm
> ;InTouchDiscTimeOut=XlLogTimeoutBit
> ;InTouchDiscSetCalculations=ExBestStdWerte
> ;InTouchDiscResetHourCounter=ExLöscheStdMin
> ;InTouchDiscResetQuarterHourCounter=ExLösche15StdMin
> ;InTouchDIntErrorNumber=XlLogErrorNr
> ;InTouchIntPrintBitMaskDay=ExT_Druck
> ;InTouchIntPrintBitMaskMonth=ExM_Druck

> [Pfade]
> ;XlArchiveDir=D:\Archiv
> ;XmlDir=D:\Into_110\PROJEKTNAME\XML

> [Vorlagen]
> ;XlTemplateDayFilePath=D:\XlLog\T_vorl.xlsx
> ;XlTemplateMonthFilePath=D:\XlLog\M_vorl.xlsx
> ;XlPassword=Passwort
> ;XlDayFileFirstRowToWrite=10
> ;XlMonthFileFirstRowToWrite=8
> ;XlPosOffsetMin=5
> ;XlNegOffsetMin=5

> [PDF]
> ;XlImmediatelyCreatePdf=0
> ;PdfConvertStartHour=0
> ;PdfConverterPath=D:\XlLog\LibreOfficePortable\LibreOfficeCalcPortable.exe
> ;PdfConverterArgs=- calc - invisible - convert - to pdf \*Quelle*\ -outdir \*Ziel*\
> ;PdfConverterPath=D:\XlLog\XlOffice2Pdf.exe
> ;PdfConverterArgs=*Quelle* *Ziel*
> ;PdfConverterPath=D:\XlLog\Xl2Pdf.exe
> ;PdfConverterArgs=*Quelle* *Ziel*

> [Druck]
> ;PrintStartHour=4
> ;PrintAppPath=D:\XlLog\PdfToPrinter.exe
> ;PrintAppArgs=*Quelle*
> ;PrintAppPath=D:\XlLog\XlOfficePrint.exe
> ;PrintAppArgs="*Quelle*" "HP OfficeJet Pro 8210" pages=*Seiten* 

***

# Welcome to the bitcoin_value wiki!

## The output of files is set as follows:
1. output the data to files named BTC_ETH.csv
2. There is one line per "bid, so a "buy" entry and a "sell" entry won't exist on the same line.
3. If the program is run a second (or third, fourth...) time, and the BTC_ETH.csv file exists, then
 the new data will be appended to the existing file.

# Compiling into an executable with Nuitka
Must have Python2.7 installed for Nuitka to work, even though we are compiling 3.6 code
Must have a gcc compiler installed - like MinGW
Python 27, Python36, and compiler must all be 32 bit or 64 bit
set CC=C:\MinGW64\bin\gcc.exe
set PYTHONPATH= the virtual env interpreter location if a virtual env was used in development
nuitka --standalone --python-version=3.6  keegs.py

After successful compilation:
1. add run.bat to the dist folder :   
       		cmd /k sample.exe    
		and have the user run run.bat to keep the cmd prompt open when it is done executing    
2.   add bv_inputs.txt to dist folder    
3.   copy certifi directory and certifi/cacert.pem to dist folder 
4.   copy C:\Program Files\Python36\DLLs\_socket.pyd to dist folder  
4.   create readme.txt  file of instructions   
5.   rename dist file to bitcoin_value     




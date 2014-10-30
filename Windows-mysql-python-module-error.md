In case you get this error: "error: Unable to find vcvarsall.bat" while pip installing MySQL for Python module on windows, here is the fix. The error is caused by the installer failing to find a Visual C++ compiler. 

 

You can probably fix it by installing visual studio 2008 express (which includes the VC compiler) and following the steps in 
[this link](http://rationalpie.wordpress.com/2010/01/17/building-mysqldb-for-python-on-windows/)
, but the easier way is downloading the pre-compiled version of mysql-python at 
[this link](http://www.lfd.uci.edu/~gohlke/pythonlibs/)
 (search for MySQL-python-1.2.4.win32-py2.7.exe). After installing you might have to add the installation folder to your Python interpreters paths, the folder's path is normally C:\Python27\Lib\site-packages\MySQLdb
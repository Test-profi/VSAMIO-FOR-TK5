MOSHIX SETUP VIDEO FOR TK4 
https://youtu.be/KcO8uDTNzAw


FOR TK5:
INSTEAD OF USING PUB001 (PROG 1 AND 2), USE INT001
INSTEAD OF USING PUB010 (PROG 3), USE WORK01

--
TO INCLUDE OTHER COPYBOOKS IN THE COMPILE, LOOK AT PROG 4 AND ADD TO THIS LINE:
...
//KSDSL  EXEC COBUCLG,
//            PARM.COB='LOAD,SIZE=2048K,BUF=1024K,LIB'
//COB.SYSLIB DD DSN=SYS2.VSAMIO.SOURCE,DISP=SHR         <- VSAMIO COPYBOOK LOCATION
ADD HERE
...

SOURCES: (AS I DIDNT WRITE VSAMIO OR TK5)
jaymoseley.com/hercules/vsam_io/vscobol.htm
https://www.jaymoseley.com/hercules/vs_tutor/vstutor.htm
https://www.prince-webdesign.nl/tk5

TO CHECK WHICH VOLUMES YOU HAVE AVAILABLE USING M -> 3 -> D:
https://raw.githubusercontent.com/Test-profi/VSAMIO-FOR-TK5/refs/heads/main/SEE%20DASD.gif

1. Change version number in TauDEM.rc file
2. Change version number in  commonlib.h
2. Change version number in setup.iss (in 3 places)
3. Rebuild code both 32 and 64 bit.  (Do unit tests if necessary).  For 32 bit use dgtw732dev.bluezone.usu.edu.
4. Copy executable files into \WindowsInstaller\TauDEM_Exe\win_64 and \win_32
5. Copy (or check) pyfiles to WindowsInstaller\TauDEMArcGIS
5. Open setup.iss.  Compile
6. Rename TauDEM_setup.exe to new release name
6. Create new release 
7. Add following files to release
  * Windows setup file
  * pyfiles folder zipped
  * 32 bit executables folder zipped
  * 64 bit executables folder zipped
8. Update website
  * updates.html
  * downloads2.html
  * versions.html
  * other files to document the changes made
9. Update test suite and test suite reference results data at http://hydrology.usu.edu/taudem/taudemdata/
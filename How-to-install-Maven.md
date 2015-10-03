# Windows
1. [Download latest version](https://maven.apache.org/download.cgi) - currently [3.3.3](http://www.eu.apache.org/dist/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.zip) (we need archive with "-bin.zip" suffix)
2. Unzip archive
3. Place contents of archive to some location (for example C:\Program Files\Maven) - it's important to place Maven files right into directory root. In result we will have folder **C:\Program Files\Maven\bin**
4. Add Maven binaries into PATH
    1. Press Windows-key and "R" simultaneously - run dialog will appear
    2. Write "SystemPropertiesAdvanced.exe" into run dialog and press enter - system properties (Vlastnosti systému) dialog will open
    3. Clik on Environment variables (Proměnné prostředí)
    4. In System variables (Systémové proměnné) search for variable with name PATH (or Path)
    5. Select variable PATH and click on Edit (Upravit)
    6. Add Maven binaries folder right at the end of value of PATH, also add separator ";" so for example **;C:\Program Files\Maven\bin** will be added to the end of PATH
    7. Press OK, then OK again
5. Test maven - open cmd and type "mvn -v" (Maven version needs to be there)
6. Maven is ready to go

# Linux (Ubuntu/Debian)
1. Open terminal
2. Install Maven with apt: **sudo apt-get install maven** (or just "apt-get install maven" for Debian) - confirm packages to install
3. Wait for installation
4. Test maven - open cmd and type "mvn -v" (Maven version needs to be there)
5. Maven is ready to go
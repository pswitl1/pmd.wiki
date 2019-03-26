* change JAVA_HOME to jdk in dependencies
* `git clone https://github.com/pswitl1/pmd.git`
* `cd pmd`
* `build.bat`
* Open up pmd-dist\target and unzip `pmd-bin-6.13.0-SNAPSHOT.zip`
* run test `pmd-dist\target\pmd-bin-6.13.0-SNAPSHOT\bin\pmd.bat -R cwe_tests\cwerules.xml -d cwe_tests\UncontrolledFormatString.java -f text`
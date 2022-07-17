### Description

Create a function that receives two version numbers in strings and returns an integer value that tells which one is less than, greater than or if they are equal.

Each version number can be one or more segments long each one separated by a period (.).

### Results

* -1 when the first version number is less than the second version number
* 0 when the two version numbers are equal
* 1 when the first version number is greater than the second version number 

### Examples

* Version "2" compared to "2.0" returns 0
* Version "2" compared to "2.0.0" returns 0
* Version "2" compared to "2.0.0.0" returns 0
* Version "2" compared to "2.0.0.0.0" returns 0
* Version "2" compared to "2.0.0.0.1" returns -1
* Version "2" compared to "2.1" returns -1
* Version "2.1.0" compared to "2.0.1" returns 1
* Version "2.10.0.1" compared to "2.1.0.10" returns 1
* Version "2.0.1" compared to "1.2000.1" returns 1

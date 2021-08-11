* Release 0.4.2 - 12-Aug-2021
  + Added a bespoke shell for running commands in a sandboxed environment
  + Some bug-fixes
* Release 0.3.3 - 30-Jul-2021
  + Added disclaimers to README
* Release 0.3.2 - 21-Jul-2021
  + Logging various enhancements, with secrets information hidden when logging transactions
  + Port to Windows system, with some functionality disables (password memory in background process)
* Release 0.2.2 - 18-Jul-2021
  + Fix bug: missing configuration directory for first time installation
* Release 0.2.1 - 15-Mar-2020
  + Alphabetic ordering the **listed** secrets
  + **querying** or filtering secrets by domain or access patterns
  
* Release 0.2.0 - 1-Mar-2020
  + Improved the **delete** command
  + Improved the display of secrets+ 
  + Added the **version** command to return the package's version number
  + Added the **rename** command to rename the domain and access key of a secret
  + Added the **conf** command to perform customization of the session timeout and lifetime
  + Added the **reconf** command to re-encrypt secrets with either a new device or memorable password
  + Added a logging facility

* Release 0.1.5 (base release) - 12-Feb-2020
  + encryption of secrets in AWS DynamoDB table
  + CLI interface
  + Configuration of AWS and parameters
  + Sessions to persist memorable password for a short time
  + Password strength and verification


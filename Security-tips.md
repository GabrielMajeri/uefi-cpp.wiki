For UEFI, security and integrity is very important. UEFI++ includes some utility functions for checking the security of UEFI tables.

For tables that you obtain from UEFI, use their `checkSignature()` member function to ensure their signature matches the one from the UEFI specification.

**Recommended**: For any tables, you can and you should check their integrity using the `doesCRC32Match()` function from the `CRC32.hpp` header. 
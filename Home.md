Welcome to the RhapsodyFrameworks1999 wiki!

This project intends to build a fully ABI compatible (PPC and Intel) version of several system frameworks for Rhapsody OS (last intel release) and Mac OS X Server 1.2v3 (PPC). This is intended to be used for the RhapsodiOS project. 

For project is baed on NextCodeFoundation which is a cross compiler (macOS 27) to Rhapsody OS. NextCodeFoundation produces ProjectBuilder PB.proj files and Make files so they can be compiled on a Rhapsody OS / Mac OS X Server 1.2v3. 

This code introduces #TraitRhapsodyOS and #TraitOpenNext (alias #TraitRhapsodiOS) to gate builds for those systems. 

ABI breaking changes will be behind #IF #RhapsodiOS / #OpenNext.
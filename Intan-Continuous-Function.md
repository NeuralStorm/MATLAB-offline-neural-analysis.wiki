# General Purpose
The parser_main function calls the appropriate parsing functions according to the file types present in the raw folders. If those files are Intan rhd or rhs files, the rh_parser function will be called. For general parsing and use of the subsequent codebase functions, only the parser_main function should be run by the user. The rh_parser function should not be run separately. 

This page should only be used as a reference for what the rh_parser extracts from rhs or rhd files and what it saves in the parsed mat files. 

# Extracted Data
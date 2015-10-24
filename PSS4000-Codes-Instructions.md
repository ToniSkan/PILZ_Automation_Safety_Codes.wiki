Welcome to the PILZ_Automation_Safety_Codes wiki!
To RUN PSS4000 codes:

1) Run PAS4000 software (v12)
2) Create New project, and declare Hardware
3) Assign Test Pulses to the inputs which must be category 4 according to EN ISO 13849-1
4) Create a Main Function: [Prg]
5) Create a Function [FB] and copy the two codes of the examples: Variable declaration codes and programming codes
6) Call this FB in the Main Function Prg
7) Assign the main Program Prg to Hardware FS Resource Task
8) Perform I/O Mapping according to electrical layouts
9) Build and Download to your Hardware.


----------------------------------------------------------------------------------------------------

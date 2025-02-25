This page is under construction.  

This page documents the tuning and spin-up process of NorESM3 in preparation for CMIP7.

List of primary and secondary contacts for each component

| Component          | Primary                                | Secondary                              | Comments      | 
|--------------------|----------------------------------------|----------------------------------------|---------------|
| CAM (physics)      | Ø. Seland (oyvind.seland@met.no)       | A. Gjermundsen (adag@met.no)           |               | 
| CAM (chemistry)    | M. Schulz (michaels@met.no)            | D. Olivié (dirkjlo@met.no)             |               | 
| BLOM               | M. Bentsen (mben@norceresearch.no)     |                                        |               | 
| iHAMOCC            | J. Schwinger (jrsc@norceresearch.no)   | J. Tjiputra (jetj@norceresearch.no)    |               | 
| CICE               | J. Debernard (jensd@met.no)            |                                        |               | 
| FATES/CLM          | R. Fisher (rosie.fisher@cicero.oslo.no)| K. Aas (kjetil.aas@cicero.oslo.no)     |               | 
| CISM               | H. Goelzer (heig@norceresearch.no)     | M. Petrini (mpet@norceresearch.no)     |               | 


List of possible tunable parameters.

| Component | Parameter      | Purpose          | Standard value | Allowed range | How to modify | Remark |
|-----------|----------------|------------------|----------------|---------------|---------------|--------|
| CAM       | dust_emis_fact |                  |                |               |               |        |   
| CAM       | DCS            |                  | 500.D-6        |               |               |        |
| CAM       | club_c8        |                  | 4.25           |               |               |        | 
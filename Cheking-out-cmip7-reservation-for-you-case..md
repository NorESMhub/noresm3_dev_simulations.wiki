If you want to use dedicated cmip7 reservation on olivia or betzy:

- Checkout `noresm3_0_beta26` or later (you need `ccs_config_noresm0.0.77`)
- EITHER:
  - Specify `--queue cmip7` in `./create_newcase`
  - Specify `./xmlchange --subgroup case.run JOB_QUEUE=cmip7`
- Double check your `.case.run` file It should have:
  -  on olivia:
    ```
    #SBATCH  --partition=large
    #SBATCH  --reservation=CMIP7_olivia
    ```
  -  on betzy:
    ```
    #SBATCH  --partition=normal
    #SBATCH  --reservation=CMIP7_olivia
    ```

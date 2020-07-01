1. Check out the code:

```
   git clone https://github.com/ufs-community/ufs-srweather-app.git
   cd ufs-srweather-app
```

**Note:  On Jet and Hera miniconda3 CAN NOT be loaded for running manage_externals or building the executables in Step 2.  On Hera and Jet, unload this module:**

```
   module unload miniconda3
```

On cheyenne, use ``deactivate`` to remove NPL (NCAR Package Library) from your environment.

```
   ./manage_externals/checkout_externals
```

2. Build the executables:

```
   cd src
```

Run the build script:

```
   ./build_all.sh >& build.out &
```

If this step is successful, there should be fourteen executables in ``ufs-srweather-app/exec`` and an executable for the model ``ufs-srweather-app/src/ufs_weather_model/tests/fv3.exe``.

3. Generate the workflow experiment:

```
   cd ufs-srweather-app/regional_workflow/ush
   cp config.community.sh config.sh
```
  
Edit ``config.sh`` to use an account you can charge to ``ACCOUNT``, and the name of the experiment ``EXPT_SUBDIR``.  For Cheyenne, the following parameters should be set:

```
MACHINE="cheyenne"
QUEUE_DEFAULT="regular"
QUEUE_HPSS="regular"
QUEUE_FCST="regular"
DATE_FIRST_CYCL="20190901"
DATE_LAST_CYCL="20190901"
CYCL_HRS=( "18" )
```
and the following should be added to your path on Cheyenne:

```
PATH=$PATH:/glade/p/ral/jntp/tools/rocoto/rocoto-1.3.1/bin:/glade/p/ral/jntp/GMTB/tools/NCEPLIBS-ufs-v1.0.0/intel-19.0.5/mpt-2.19/bin
```
Load the appropriate python environment for the workflow.  The workflow requires python 3, with the packages 'PyYAML', 'Jinja2', and 'f90nml' available. On Jet, Hera, and Cheyenne, this python environment has already been set up, and can be activated in the following way on Jet and Hera:

```
   module use -a /contrib/miniconda3/modulefiles
   module load miniconda3
   conda activate regional_workflow
```

On Cheyenne:

```
   module load ncarenv
   ncar_pylib /glade/p/ral/jntp/UFS_CAM/ncar_pylib_20200427
```
Then generate the workflow:
   
```
   ./generate_FV3SAR_wflow.sh
```

### On Stampede: ###

You should load the python3 module first as
```
    module load python3
```
and then install the required Python modules __f90nml__, __Jinja2__ etc. to your user's directory. After download the packages, you can run this command
```
    python3 setup.py install --user
```
to install the required packages in your HOME directory. 

If you do not want to install these Python packages, you can also set up your ``PYTHONPATH`` directory to use the installed ones for Python3.7 in ``/home1/00315/tg455890/.local/lib/python3.7/site-packages``. For example, using bash shell:
```
    export PYTHONPATH=/home1/00315/tg455890/.local/lib/python3.7/site-packages
```

4. Run the workflow:

```
   cd ufs-srweather-app/../expt_dirs/$EXPT_SUBDIR
   rocotorun -w FV3SAR_wflow.xml -d FV3SAR_wflow.db -v 10
   rocotostat -w FV3SAR_wflow.xml -d FV3SAR_wflow.db -v 10
```

For automatic resubmission of the workflow (every 3 minutes), the following line can be added to the user's crontab (use "crontab -e" to edit the cron table):

```
   */3 * * * * cd /glade/p/ral/jntp/$USER/expt_dirs/test_community && /glade/p/ral/jntp/tools/rocoto/rocoto-1.3.1/bin/rocotorun -w FV3SAR_wflow.xml -d FV3SAR_wflow.db -v 10
```

### On Stampede: ###

Since there is still no rocoto installed on Stampede2.tacc.utexas.edu and the capability to run tasks outside of **rocoto** is a work going-on, users can use Shell scripts to run the tasks one by one manually. A set of working scripts is available here, ``/work/00315/tg455890/stampede2/regional_fv3/fv3sar.odin``. The following steps is outlined for using these scripts:

    s.1 Generated the workflow as outlined in Step 3 above.
    s.2 Copy the scripts in "/work/00315/tg455890/stampede2/regional_fv3/fv3sar.odin" to any working directory, let it be FV3SCRIPT.
    s.3 Link file "var_defns.sh" from "ufs-srweather-app/../expt_dirs/$EXPT_SUBDIR" to FV3SCRIPT.
    s.4 In each of the following shell scripts, check the resource claims (nodes, ppn, walltime, queue etc.) are appropriate for each of your jobs.

            > nodes=35
            > ppn=24
            > numprocess=$(( nodes*ppn ))
            > walltime="02:50:00"
            > queue="normal"
        
        1) run_grid.sh
        2) run_orog.sh
        3) run_sfc.sh
        4) get_files.sh (check the sets for "EXTFILE_BASE" in the file)
        5) run_ics.sh
        6) run_lbc.sh
        7) run_fv3sar.sh
        8) run_post.sh (can be run just after "run_fv3sar.sh" is submitted successfully)
        
    s.5 Run the scripts following the order in s.4 from directory FV3SCRIPT:
    
        

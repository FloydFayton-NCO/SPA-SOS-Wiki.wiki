==''' Restarting NAM '''==
'''Failed restart symptoms'''

'''A case of missing 006h restart file'''
* Restart run crashes within minutes of starting.
* Error messages in the log resemble the following-  
      "Unable to open nemsio file restart_file_06_nemsio in DOMAIN_INITIALIZE ABORTING!"
       "0.097 + mv nmmb_rst_01_nio_006h_00m_00.00s restart_file_01_nemsio" 
       "mv: cannot stat 'nmmb_rst_01_nio_006h_00m_00.00s': No such file or directory”
'''Cause in this case'''
* The major cause of a failed restart, when a restart file does exist is in the NAM ex-script: 
      /lfs/h1/ops/prod/packages/nam.v4.2.0/scripts/exnam_fcst.sh
      lasthour=`ls -1rt restartdone.0${domain}.????h_* | tail -1 | cut -c 18-19`
      let lasthour_0$domain=$lasthour
This will make lasthour_0?=6, instead of the intended 06.
Later, lasthour gets reset with logic like this:
    lasthour=`(echo "$lasthour_01" ; echo "$lasthour_02" ; echo "$lasthour_03" ; echo "$lasthour_04" ; echo "$lasthour_05" ; echo "$lasthour_06") | sort    
    -nr | tail -n1`
At this point, lasthour=6, instead of 06
And finally, this fails:
     mv nmmb_rst_${numdomain}_nio_00${lasthour}h_00m_00.00s restart_file_${numdomain}_nemsio 
As 006h never exists; the filename is 0006h.

'''Solution'''
*Clear out old  fcstdone* files by moving them to a different directory or name, and rerun again.
*The run will assume no restart existed and write new fcstdone* files

==''' HYSPLIT CTBTO '''==

===''' How to resubmit CTBTO '''===

In the event that the SDM submits bad/old data for CTBTO and needs to resubmit then please do the following:
*Kill any currently running ctbto jobs
*Force complete: /prod/primary/ondemand/hysplit/v8.0/ctbto
*rm /lfs/h1/ops/prod/dcom/ctbto/ctbto_input_YYYYMMDDHH.txt
<br>

Where YYYYMMDD is the current day and HH is the current hour.
General instructions to run on demand cases 

*To run hysplit_wafs, run first
**1- A case 2 via setup_hysplit, then after post job finishes
**2- setup_hysplit_wafs

*To run issue_rsmc, run first 
**1- A case 1 via setup_hysplit, then after post job finishes 
**2- setup_hysplit_issue_rsmc_web

*More details about running the model on demand are in the last page titled "SDM instructions" of the v8 implementation instructions: https://docs.google.com/document/d/1gO8VF1jxlZKobWJX7xk1nr6-ZbMw-HAinkFStSS4h3s/edit?pli=1


=='''NWPS'''==

==='''jnwps_prep failure'''===
* If the jnwps_$wfo_prep job fails due to missing control files (in /lfs/h1/ops/prod/dcom/$PDY/wgrbbul/nwps/NWPSWINDGRID_$wfo_*tar.gz),

        FATAL ERROR: CTL file from AWIPS is corrupt. NWPS will not be executed.
please set/force the WFO family to complete.  The local forecast office will receive information on why the job failed via the public NWPS status webpage, http://www.nco.ncep.noaa.gov/pmb/spa/nwps/, by ''clicking'' on the appropriate row under the "Run Info" column.

Please contact WFO to resubmit the data.

==='''jnwps_prdgen_cgn failure'''===
''Added Apr 07, 2023''

If a jnwps_prdgen_cgn job fails with error similar to the following:
  Preparing input file for: CG2
     Copying grib2 from /lfs/f1/ops/prod/tmp/pnwps_pqr_prod/output/grib2/CG2/
  /lfs/h1/ops/prod/packages/nwps.v1.4.8/ush/prdgen.sh: line 145: cd: /lfs/f1/ops/prod/tmp/pnwps_pqr_prod/output/grib2/CG2: No such file or directory
  cp: cannot stat '/lfs/f1/ops/prod/tmp/pnwps_pqr_prod/output/grib2/CG2/pqr_nwps_CG2_20230319_1800.grib2': No such file or directory

# As user ops.prod ''(or ops.para for a para failure)'', save a '''''copy''''' of the job's working directory. <br />For example, ''if the job output file contains'': <code>DATA=/lfs/f1/ops/prod/tmp/pnwps_pqr_prod</code>'', then'': <br />
#;<code>(datadir=/lfs/f1/ops/prod/tmp/pnwps_pqr_prod; cp -pr $datadir /lfs/h1/nco/ptmp/$USER/$(basename $datadir).failed.$(date +%Y%m%d_%H%M%S))</code><br />
# Check the output file from upstream post job jnwps_post_cgn for the same WFO.  If that output file has an error such as:<br />
#;  <pre>cd: /lfs/f1/ops/prod/tmp/pnwps_pqr_prod/output/grib2/CG2: No such file or directory</pre>
#*'''Rerun jnwps_post_cgn''' before rerunning jnwps_prdgen_cgn

==='''jnwps_wavetrack_cg1 failure'''===
''Updated Jan 30, 2024 - This temporary procedure applies to nwps v1.4.10''

The job output file from jnwps_wavetrack_cgi contains many distracting but non-critical warning messages.
If the job fails with no FATAL message or obvious cause at the end of the job output, as in:
<pre>
=================================
=                               =
=  Running Wave System Tracking =
= Computational Grid: 1         =
=                               = 
=================================
+++ 101 + ERROR 0
+++ 101 + set +ex
/var/spool/pbs/mom_priv/jobs/130900204.dbqs01.SC: line 91: 39441 Terminated              ${HOMEnwps}/jobs/JNWPS_WAVETRACK
Killed by signal (likely via qdel)
</pre>
* Look for the FATAL message in the files under the '''logs''' subdirectory of the working directory ($DATA).  For this job you'll probably find it in $DATA/logs/run_ww3_systrk_exe_error.log.

If $DATA/logs/run_ww3_systrk_exe_error.log contains a message similar to the following ''(the reported number of color bins may vary)'':
<pre>
Traceback (most recent call last):
  File "/lfs/h1/ops/prod/packages/nwps.v1.4.10/ush/python/ww3_systrk_cluster_parallel.py", line 672, in <module>
    norm = BoundaryNorm(clevs, ncolors=plt.cm.jet.N, clip=True)
  File "/apps/prod/python-modules/3.8.6/intel/19.1.3.304/lib/python3.8/site-packages/matplotlib/colors.py", line 1486, in __init__
    raise ValueError(f"There are {self._N} color bins including "
ValueError: There are 259 color bins including extensions, but ncolors = 256; ncolors must equal or exceed the number of bins
</pre>
'''* Save a copy of the working dir ''(keep the original in place)'''''
* In ecFlow UI:
** Select the failed jnwps_wavetrack_cg1 task and click "Edit" in Info panel
** In the top section before the PBS cards, change nwps_ver from v1.4.10 to v1.4.11
** Click the "Submit" button in the top right corner for a one-time run with this version.
* Confirm the new run is using nwps.v1.4.11

If that does not work, save another copy of the working directory, then try a rerun from the prep job down by requeuing the family for that WFO and hope fresh input data from one source or another does the trick.

=='''MAG'''==

''' Please refer to ecFlow manual pages for the mag processor jobs for following questions'''

* How to determine which script command(s) failed in a MAG_processor job
* How to Skip Forecast Hours in MAG Processing

'''MAG send2web Failure '''

For an extended RZDM outage, please do following to stop creating the transfer list files so that it won't sync the history data when the server returns from an extended outage:

* In ecFlowview, under /prod/mag family, change the value of the "SYNC_TO_A" (College Park) and/or "SYNC_TO_B" (Boulder) variable(s) from "YES" to "NO".  After the server(s) return, change it back to "YES".
* ''The above change won't be recognized by any mag processor jobs that are already active.  So, those active jobs may requeue their respective send2web_[AB] tasks.  To avoid extra send2web failures you can suspend the send2web_A family if the outage is in College Park or send2web_B for Boulder.  Please remember to resume the family when the server returns.''
* See the /prod/primary/cron/mag manual page in ecFlow for more details.
 
'''MAG Processor Failure '''

For MAG processor failures where a fix is not available, do the following:

<ol><li>For observation or analysis model types failure, insert "000" into the cycle status file since there are no forecast hours, just the analysis:

* <code>cd /lfs/h1/ops/prod/com/mag/vX.XX/status</code> (where X.XX is the latest version)

For the failed obs/analysis type do

* <code>echo 000 > <i>type</i>_<i>PDY</i><i>CC</i></code>

where type = uair, skewt, rtma, or rtma-guam, PDY is the YYYYMMDD for the failed run, and CC is cycle time.   This will cause the MAG processor job to skip that type/cycle.
</li>
<li>For the other models, insert the maximum forecast hour into the cycle status file:

* <code>cd /lfs/h1/ops/prod/com/mag/vX.XX/status</code> (where X.XX is the latest version)

For the failed model do

* <code>echo FHR > <i>type</i>_<i>PDY</i><i>CC</i></code>

where type = rap, gfs, gefs-spag, etc., PDY is the YYYYMMDD for the failed run, CC is cycle time, and FHR is a 3 digit number that is the maximum forecast hour for that model (e.g. 018 for RAP, 084 for NAM, 384 for GFS, etc.).  Again, this will cause the MAG processor job to skip that type/cycle.  
<br />
To see the max forecast hour for each model:

* <code>view /lfs/h1/ops/prod/packages/mag.vX.Y.Z/parm/MAG_sync_table.tbl</code> (where X.Y.Z is the latest version)

and look at the last column for the model in question in this table.   
</li>
<li>
Also you can insert 999 into the cycle status file regardless of observation models or not.

* <code>cd /lfs/h1/ops/prod/com/mag/vX.XX/status</code> (where X.XX is the latest version)

For the failed model do

* <code>echo 999 > <i>type</i>_<i>PDY</i><i>CC</i></code>
</li></ol>

=='''NCEP/FNMOC Combined Wave Ensemble'''==
Updated on 03/27/2020 to point to dell location

If FNMOC data is corrupt - set "RUN_FNMOC=NO" in /lfs/h1/ops/prod/packages/wave_nfcens.vX.X.X/jobs/JWAVE_NFCENS (where X.X.X is the current wave_nfcens version) to run with only NCEP ensemble members.

=='''NOS OFS Failure'''==

===For any NOS OFS job failure (normally two J-JOBS: PREP and nowcast/forecast jobs). Please save the working directories and log files before trying any reruns. It is very important for failure diagnosis. :===

===In the event of a NOSOFS forecast job failure :===

==== If the nowcast/forecast run does not finish due to external issues (for example, hardware failure, system performance issue, external interruption etc.): ====

* For all models except WCOFS_DA and CREOFS, resubmit the nowcast/forecast job JNOS_OFS_NOWCST_FCST and the model will rerun nowcast/forecast or continue the forecast run from where it stops.
* For WCOFS_DA and CREOFS, clean up or remove the working directory and resubmit the nowcast/forecast job JNOS_OFS_NOWCST_FCST and the model will rerun the nowcast/forecast from the beginning.

==== If the nowcast/forecast run stopped due to other reasons (for example, model blows up due to abnormal forcing conditions):==== 

* Save the working directory with all files (do not use cp -h option, make sure all files are preserved for further investigation).<br>
* If the nowcast/forecast job fails NOT due to err=99, then check the cause of job failure and contact on-call SPA if needed.<br>
* If the nowcast/forecast job fails due to err=99, then check the last runtype to find out if it fails at nowcast or forecast, such as the following:
     $ grep -e " + err=99" -e " + runtype="  nos_cbofs_nowcst_fcst_06.o3861977 
     11 + runtype=nowcast
     5 + runtype=nowcast
     129 + runtype=forecast
     141 + err=99
* If the job fails at nowcast/forecast, then rerun from PREP job to NOWCAST/FORECAST job.   
* If the rerun still fails, then REDUCE INTEGRATION TIME STEP by following the steps below (SFBOFS is used as example).
** Check the model run logfile in working directory, for instance, for ''SFBOFS'', “nos.''sfbofs''.nowcast.{YYYYMMDD}.t{cc}z.log” and “nos.''sfbofs''.forecast.{YYYYMMDD}.t{cc}z.log”, the problems should be identified from the above two log files.
**If the hydrodynamic model has instability problems, for instance, and the above model logfile contains the message “NaN”, “Blowing-up” or “Abnormal termination: BLOWUP” (which will result in the file $DATA/corms.fcst being populated), 
***then manually reduce time step by half by changing the values of “DELT_MODEL” and "EXTSTEP_SECONDS” (if present) in OFS main control file, fix/*ofs/nos.*ofs.ctl in the nosofs package directory. Using ''SFBOFS'' as an example:  /lfs/h1/ops/prod/packages/nosofs.v3.4.2/fix/''sfbofs''/nos.''sfbofs''.ctl. 
***In case the original DELT_MODEL is an odd number, please round down to the largest integer less than half of DELT_MODEL. DELT_MODEL and EXTSTEP_SECONDS have to be changed to the same value (integer number for the former and real number for the latter). 
***For CREOFS, DELT in nos.creofs.river.ctl has to be changed accordingly (to the value of DELT_MODEL/3600) as well. 
***You may also wish to increase the number of tasks for the job in order to compensate for the increased timesteps. To do so, edit the same file (fix/*ofs/nos.*ofs.ctl in the nosofs package directory) to double the value of TOTAL_TASKS (e.g., from 140 to 280), and do the same for the NTASK ecflow variable (these numbers must match). Note that increasing the number of tasks beyond doubling will provide little or no speedup.
** Rerun the PREP and NOWCAST/FORECAST jobs. The developers have requested that we save off the working directories in these situations in order to facilitate their diagnosis (set KEEPDATA to YES in ecflow for the forecast job).
** After the successful rerun, change back to the original “DELT_MODEL” and EXTSTEP_SECONDS” in the main control file.  For CREOFS, change DELT back to the original value in nos.creofs.river.ctl.
** Log the event and inform NOS modeling team of the occurrence for further investigation.
** If the rerun still fails, save working directories, inform SDM and on-call SPA for further investigation. Contact NOS Modeling Team for assistance: (call primary / backup NOS support and email “nos.co-ops.modelingteam@noaa.gov”)

=='''RCDAS Failure'''==
''Updated Oct. 30, 2022''

===In the event of a RCDAS prep job failure :===

Note that rcdas_prep runs two days delayed.  So, eg, on 201811'''20''', rcdas_prep will process 201811'''18''' ''(thus the refs to $PDYm2 below)''.

==== If the job failed with a fatal message about a snow, ice or sst file being too old or too new ====

See instructions for each type of msg below:

*'''''fatal error snowdepth file newer than analysis time'''''
:Move the current file out of the way and replace it with the file from the previous day, and rerun. Eg:
    mv /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/snowdepth.${PDYm2}00.gbl.grb /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/snowdepth.${PDYm2}00.gbl.grb.TOO_NEW
    cp /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDY'''m3'''}/snowdepth.${PDY'''m3'''}00.gbl.grb /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/snowdepth.${PDYm2}00.gbl.grb

*'''''fatal error snowdepth file is more than 96 hours old'''''
Change the fatal error to warning for snowdepth data issue, under the rcdas software directory ''(/lfs/h1/ops/prod/packages/rcdas.v1.2.0 at the time of this writing)'', and:
    cp -p scripts/exrcdas_prep.sh scripts/exrcdas_prep.sh.HOLD
    cp scripts/exrcdas_prep.sh.WARN scripts/exrcdas_prep.sh
:Rerun. Then restore the original version of the script:
    mv scripts/exrcdas_prep.sh.HOLD scripts/exrcdas_prep.sh

*'''''fatal error ice file is too new''''':
:Move the current file out of the way and replace it with the file from the previous day and rerun. Eg:
    mv /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/ice.${PDYm2}00.gbl.grb /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/ice.${PDYm2}00.gbl.grb.TOO_NEW
    cp /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDY'''m3'''}/ice.${PDY'''m3'''}00.gbl.grb  /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/ice.${PDYm2}00.gbl.grb 

*'''''fatal error ice file is more than 48 hours old'''''
:Move the current file out of the way and look for a newer file in dcom. Eg:
    mv /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/ice.${PDYm2}00.gbl.grb /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/ice.${PDYm2}00.gbl.grb.TOO_OLD
    cp /lfs/h1/ops/prod/dcom/${PDY'''m2'''}/wgrbbul/imssnow.grb /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/ice.${PDYm2}00.gbl.grb
:and rerun.  ''Note that in this case $PDYm2 was used for the new imssnow file from dcom.  That's because the first run likely grabbed the file for $PDYm3 and we want one day newer than that.  If you are unsure, check the output to see which file was picked up by the failed run.''
 
:We have more leeway with the ice file, so that may do the trick.  '''''If not,''''' you can temporarily modify the script to change the "fatal" mode to "warn" mode '''''for the line that is causing a failure'''''. Eg,:
    cp -p scripts/exrcdas_prep.sh scripts/exrcdas_prep.sh.HOLD
    cp scripts/exrcdas_prep.sh.WARN scripts/exrcdas_prep.sh
:Then rerun and restore the original version of the script.
    mv scripts/exrcdas_prep.sh.HOLD scripts/exrcdas_prep.sh

:''(instructions for sst not included because we haven't hit that issue recently and this entry is long enough already!)''

==== If a failure was related to a prepbufr file that needs to be regenerated ====

# Save the working directory with all files. (do not use cp -h option, make sure all files are preserved for further investigation)
# Remove the /lfs/h1/ops/prod/com/rcdas/v1.2/rcdas.${PDYm2}/done.prebufr2.${PDYm2}00 file before rerun of failed rcdas_prep job
# Check that there should be 8 prepbufr2.${PDYm2}00[03,06,09,12,15,18,21] files generated by the rcdas_prep job



=='''HIRESW '''==
==='''HIRESW ARW MEM1/AK - /hiresw/arw/mem1/ak/jhiresw_forecast failure with exit code 174'''===
''Updated: December 28 2021''

''Updated: July 27 2022''

''Updated: January 4 2023''

''Updated: January 17 2024''

In the case of hiresw_arw_ak_forecast job failure with exit code 174 and "segmentation fault" in rsl.error* files in working directory:

# Suspend the arw/mem1/ak family and kill any currently running tasks under it in the ecflow_ui (right-click task and select  special > kill)
# Save the following directories in /lfs/f1/ops/prod/tmp/ by renaming them with '''.failed.$PDY''' appended to the end (e.g. hiresw.forecast_ak_arw_06_prod'''.failed.$PDY'''/) They will be moved to  /lfs/h1/nco/ptmp/ops.prod/ at a later step to save time. NOTE: following examples are for 06z failure. For 18z rename *_18_prod/ directories instead
 /lfs/f1/ops/prod/tmp/hiresw.ungrib_ak_arw_06_prod
 /lfs/f1/ops/prod/tmp/hiresw.metgrid_ak_arw_06_prod
 /lfs/f1/ops/prod/tmp/hiresw.forecast_ak_arw_06_prod
 /lfs/f1/ops/prod/tmp/hiresw.prdgen_ak_arw_06_prod/
 /lfs/f1/ops/prod/tmp/hiresw.smartinit_ak_arw_06_prod/
# <code>cd /lfs/h1/ops/prod/packages/hiresw.${hiresw_ver}/parm/arw</code>
# <code>cp -p hiresw_arw_namelist.input_in_ak_model hiresw_arw_namelist.input_in_ak_model.orig</code>
# <code>cp hiresw_arw_namelist.input_in_ak_model.timestep13 hiresw_arw_namelist.input_in_ak_model</code>
# Requeue from the arw/mem1/ak family and unsuspend. (All completed and failed jobs will be re-run)
# After the mem1/ak jobs run complete, revert back the hiresw_arw_namelist.input_in_ak_model file
## <code> cd /lfs/h1/ops/prod/packages/hiresw.${hiresw_ver}/parm/arw</code>
## <code> cp -p hiresw_arw_namelist.input_in_ak_model.orig hiresw_arw_namelist.input_in_ak_model</code>
# Move the renamed *.failed.$PDY working directories to a new directory under ptmp: e.g. /lfs/h1/nco/ptmp/ops.prod/hiresw_ak_arw_06.failed.$PDY/
# If the forecast job still fails after the above steps please call SPA for help.

=='''Saving job output directory for future troubleshooting: Procedures for saving HRRR Forecast working directory '''==
'''Initial entry: November 13, 2019'''

'''Updated 09/28/2021 '''

'''Updated 07/27/2022 '''

''' NOTE: This procedure applies to models that don't have a restart capability, like the hrrr_fcst_prod_{cyc} job, that that do not have a unique working directory name and the content within the working directory will be overwritten by a rerun. If the working directory name is unique, with a PID, then a simple move within the same file system can be done. '''

1) sudo -u ops.prod -i

2) 'cd /lfs/f1/ops/prod/tmp/' 
   You can determine where the job output directory is located, from the job output file.

3) mv hrrr_conus_fcst_prod_{fcstHR} hrrr_conus_fcst_prod_{fcstHR}.PDY <- This will give you plenty of time to get the forecast running again. Rather than waiting for the move to complete before a rerun.

4) the hrrr forecast job links the following hrrr com wrf_inout data file and please save them for further investigation - 
   for hrrr conus forecast job: 'cd /lfs/h1/ops/prod/com/hrrr/v4.1/hrrr.$PDY/conus/; cp -p hrrr.t${CC}z.wrf_inout hrrr.t${CC}z.wrf_inout.save'
   for hrrr alaska forecast job: 'cd /lfs/h1/ops/prod/com/hrrr/v4.1/hrrr.$PDY/alaska/; cp -p hrrrak.t${CC}z.wrf_inout hrrrak.t${CC}z.wrf_inout.save'

5) Restart the HRRR forecast job on ECFlow

6) 'mv hrrr_conus_fcst_prod_{fcstHR}.PDY /lfs/h1/nco/ptmp/ops.prod/'



=='''HWRF '''==
===''' HWRF forecast job failure '''===
'''Added Aug 2, 2017'''
'''Updated Dec. 28, 2021'''

If one of the coupled HWRF forecast jobs (forecast/model/wrfpom, wrfww3pom, or wrfhycom) fails '''due to the coupler failure''' (check the job output for "CRITICAL FAILURE: Coupled forecast job failed with coupler aborting. Aborting" and maybe "Please fallback to uncoupled atmosphere standalone forecast job"), do the following: 

1. Leave the failed forecast job "aborted" on the graph before doing steps 2-5.

2. Kill all the running jobs in this storm's "post" family (hycom_post, post1, post2, products).

3. Requeue the "post" family

4. Set-to-complete post/hycom_post and wave_post jobs.

5. Execute the model/wrf job (not the job that failed).

6. After the model/wrf job starts running (green on ecFlow), set-to-complete the forecast job that failed so that the queued post family jobs can automatically start running as well.

===''' HWRF ENSDA job failure '''===
'''Added Aug 21, 2020'''

'''Updated July 27. 2022'''

HWRF ensda jobs failure due to storm name change for previous cycle 

'''Background''': If NHC change storm name for the previous cycle between $preCyc + 2:40 and  $cyc + 2:40, it would cause hwrf_ensda_relocate_pre_$cyc job failure if there is ensda run for that cycle. The storm name change usually happens when NHC update the storm name to change from unnamed storm (number) to named storm.  Or sometime they decide to change back the named storm to number. That would cause storm name mismatched for already created files in previous cycle that would be used in current cycle.

'''Symptom''': Check if hwrf_ensda_relocate_pre job fails with error “OSError: [Errno 2] No such file or directory” such as following:

hwrf1_ensda_relocate_pre_06 (07/30/2020)
OSError: [Errno 2] No such file or directory:
/lfs/h1/ops/prod/com/hwrf/v13.2/hwrf.20200730/00/isaias09l.2020073000.trak.hwrf.atcfunix.mem001


'''Procedure''': 

1.  check to see if the storm name change is between number name or real storm name:
(If you know the name it looks for is an incorrect spelled storm name, go to #2. )

 a).Check if similar files exist for same storm ID in previous cycle COM directory. but with different storm name 
 (usually as unnamed storm with number)

Example: 

cd /lfs/h1/ops/prod/com/hwrf/v13.2/hwrf.20200730/00

ls *09l.2020073000.trak.hwrf.atcfunix.mem001

''(return:) nine09l.2020073000.trak.hwrf.atcfunix.mem001''

Then check if the other files for the same storm ID starts with nine09l*


 b). Check the last entry of the storm ID for the previous cycle in gfs tcvital file to see if it has same the name as 
 it is in the error message.
grep “${YYMMDD} ${preCC}” /lfs/h1/ops/prod/com/gfs/v16.2/syndat/syndat_tcvitals.2020|grep –i $stormID|tail -1

For example: 
grep "20200730 00" /lfs/h1/ops/prod/com/gfs/v16.2/syndat//syndat_tcvitals.2020|grep -i 09L|tail -1

''(return:) “NHC  09L ISAIAS    20200730 0000 157N 0663W 285 088 1004 1009 0334 23 278 0556 -999 -999 0222 M -999 -999 -999 -999 72 255N  808W -999 -999 -999 -999”''



 c).create another set of files with other name in com
In above example the storm name was changed from number (nine) to named storm (Isaias) for 00Z cycle in gfs tcvital , that cause hwrf1_ensda_relocate_pre_06  job failure.

The work around is creating another set of files for named storm that is complained missing. Usually there are a lot of files, so we prefer to use symbolic link.

cd /lfs/h1/ops/prod/com/hwrf.20200730/00
 
for file in `ls nine09l*`; do newName=`echo $file|sed "s/nine/isaias/"`; ln -sf $file $newName; done

 d).Then restart the failed ensda job.

2. If the unmatched storm names is because the name in tcvital is incorrect spelling. Need to update the gfs tcvital file to correct the name and restart the hwrf for that storm from top

For example: 

08/18 18Z hwrf1_ensda_relocate_pre_18 failure
OSError: [Errno 2] No such file or directory: /lfs/h1/ops/prod/com/hwrf.20200818/12/genieve12e.2020081812.trak.hwrf.atcfunix.mem001

The storm name genieve it looked for is incorrect. the correct storm name is genevieve. That comes from gfc tcvital. To confirm and fix it, do following:

 a). Check if similar files exist for same storm ID in previous cycle COM director
cd /lfs/h1/ops/prod/com/hwrf.20200818/12

ls *12e.2020081812.trak.hwrf.atcfunix.mem001

''(return:) genevieve12e.2020081812.trak.hwrf.atcfunix.mem001''

 b).  Check the last entry of the storm ID for the previous cycle and current cycle in gfs tcvital file to see if 
 it is same as the name in the error message.

grep "20200818 12" /lfs/h1/ops/prod/com/gfs/v16.2/syndat/syndat_tcvitals |grep -i 12e |tail -1

''NHC  12E GENIEVE   20200818 1200 183N 1084W 310 098 0950 1010 0278 59 028 0241 0204 0148 0167 D 0111 0093 0056 0074 72 239N 1144W 0046 0037 0028 0037''

grep "20200818 1800" /lfs/h1/ops/prod/com/gfs/v16.2/syndat/syndat_tcvitals.2020 |grep -i 12e |tail -1

''NHC  12E GENIEVE   20200818 1800 183N 1084W 310 051 0950 1010 0278 59 028 0241 0204 0148 0167 D 0111 0093 0056 0074 72 241N 1150W 0046 0037 0028 0037''

 c).Copy the original gfs tcvital file:
cp -p /lfs/h1/ops/prod/com/gfs/v16.2/syndat/syndat_tcvitals.2020  to /lfs/h1/ops/prod/com/gfs/v16.2/syndat/syndat_tcvitals.2020.20200818

 d).Update the above two entries to the correct name to GENEVIEVE in syndat_tcvitals.2020. 

 e).Then restart the hwrf from top 
 kill running jobs for that storm , requeue the family, manually release the cleanup then launch job

==''' SREF '''==
===''' SREF NMB forecast job failure '''===
'''Added 02/04/2016.  spcsref info updated 03/20/2018'''.

Updated on 03/27/2020 to point to the dell location

Updated on 07/27/2022 for WCOSS2

If sref nmb forecast job fails at /lfs/h1/ops/prod/packages/sref.vX.X.X/exec/sref_wrf_nmb_normalsoil (where X.X.X is the current version) with "ERROR 139", following instruction below

1) cd failed member working directory /lfs/f1/ops/prod/tmp/sref_NMB_fcst_$cyc_prod/fcst.$mem (where mem=n01,n02,...,n06, p01,p02,...,p06) to check what is the last hour job processed.

   ls -lrt nmmb_hst_01_nio_00*h_00m_00.00s       
2) wait until /prod/primary/??/sref/v7.1/??z/nmb/ctl/jsref_wrf_fcst job to complete, then copy control members' forecast file from latest processed fcst files to 87 hours in the working dirctory

   cp /lfs/f1/ops/prod/tmp/sref_NMB_fcst_15_prod/fcst.ctl/nmmb_hst_01_nio_00??h_h_00m_00.00s /lfs/f1/ops/prod/tmp/sref_NMB_fcst_15_prod/fcst.$mem/.
  
   where ?? should be from the last forecast hour that job processed to 87 hours
 
   echo done > /lfs/f1/ops/prod/tmp/sref_NMB_fcst_$cyc_prod/fcst.$mem/fcst.$mem.done
3) set forecast job to complete

'''Updated 03/20/2018'''

4) See special procedures for [[#SPCSREF|SPCSREF ]]

===''' SREF ARW forecast job failure '''===
Added 03/20/2018<br>
Updated on 03/27/2020 to point to dell location.<br>
'''Updated on 03/21/2021 for immediate failure'''

'''Updated on 07/27/2022 for WCOSS2'''

1) cd failed member working directory /lfs/f1/ops/prod/tmp/sref_ARW_fcst_$cyc_prod/fcst.$mem (where mem=n01,n02,...,n06, p01,p02,...,p06) to check what is the last hour job processed.
   ls -ltr wrfout_d01_*00:00   (in format of wrfout_d01_$yyyy-$mm-$dd_$hh:00:00 )

2) '''If there are no wrfout_d01_* files''', do the following:
  grep -A3 FATAL rsl.error.*
If you see:
   -------------- FATAL CALLED ---------------
   FATAL CALLED FROM FILE:  <stdin>  LINE:    1330
   Please choose diffusion coefficient scheme
   -------------------------------------------
* save a copy of the current directory for later review ''(that is, just this subdirectory for the failed job)''
* rerun failed job
'''Otherwise''', move on to next step.

3) wait until /prod/primary/??/sref/v?.?/??z/arw/ctl/jsref_wrf_fcst job to complete, then copy control member's forecast file for the remaining forecast hours including the last processed hour (in the failed member) in the working directory. Totally should be 88 wrfout_d01 files in the failed member working directory after the copy step

   cp /lfs/f1/ops/prod/tmp/sref_ARW_fcst_$cyc_prod/fcst.ctl/wrfout_d01_$yyyy-$mm-$dd_$hh:00:00  /lfs/f1/ops/prod/tmp/sref_ARW_fcst_$cyc_prod/fcst.$mem/.
  
   For example:
   For the 03/19/2018 sref_wrfarw_fcst_n1_21 failure, the last file it created was wrfout_d01_2018-03-20_13:00:00.
   copy the forecast files from wrfout_d01_2018-03-20_13:00:00 up to the last forecast hour wrfout_d01_2018-03-23_12:00:00 in the fcst.ctl to fcst.n01 working directory
  
   where $mm/$dd/$hh should be from the last forecast time that failed job processed to 87 forecast hours

4) echo done > /lfs/f1/ops/prod/tmp/sref_ARW_fcst_$cyc_prod/fcst.$mem/fcst.$mem.done

5) set failed forecast job to complete, and leave the post and gempak jobs running

6) See special procedures for [[#SPCSREF|SPCSREF ]]

=='''SPCSREF '''==
==='''In the event spcsref_gempak_postmgr hits wall clock '''===
'''Added 03/20/2018'''

If jspcsref_gempak_postmgr fails due to hitting the wall clock, it is likely due to a failure of one or more upstream sref_wrfarw or sref_wrfnmb member jobs.  If an sref workaround has already been put in place and the sref_wrf???_post_$mem job for the offending model(s) and member(s) are already running and well on their way, you can rerun jspcsref_gempak_postmgr right away.  Otherwise, ''assuming at least some sref members have run successfully'', just set any remaining "f??_done" events to release the corresponding spcsref_pgrb212_gempak_f?? jobs.  Those jobs will then run with whatever members are available.

If an spcsref_pgrb212_f?? job then fails with an error message indicating that ''no'' members are available, then wait and try rerunning soon after some upstream sref_wrf???_post jobs have gotten past that forecast hour.  ''(If the job still fails, check the setting for <code>$COMINref</code>.)''


=='''GODAS '''==
==='''GODAS2 analysis job failure '''===
'''Added 11/13/2019'''

'''Added 07/27/2022'''

If the jgodas2_analysis job fails with the following return code, RC=24 for the wind forcing files (*.mom),

    forrtl: severe (24): end-of-file during read, unit 21, file  
   /lfs/f1/ops/prod/tmp/godas2_analysis.53233/taux.mom

1) Save the wind forcing files by backing up the working directory.

2) Copy the wind forcing files from GODAS1 to GODAS2 and rerun the analysis,

    cp /lfs/h1/ops/prod/com/godas/v1.1/godas.${PDY}/*mom //lfs/h1/ops/prod/com/godas/v1.1/godas2.${PDY}/

==='''GODAS2 post job failure '''===
'''Added 11/13/2019'''

'''Added 07/28/2022'''

If the godas2_post job fails at /lfs/h1/ops/prod/packages/godas.v1.1.1/exec/godas_nc2grib with the following error err=32 , 
   2 + /lfs/h1/ops/prod/packages/godas.v1.1.1/exec/godas_nc2grib time_mean.002017.10.03.P.nc
   2 + export err=32

1). Check any "NaN" in the upstream godas2_analysis job, either vim it or grep as following:
    grep "NaN" godas2_analysis.o*
2). If there are "NaN" in godas2_analysis job, then save the godas2 restart and time_mean data files first, then copy the godas restart and time_mean data files to godas2, rerun the godas2_post job. Such as - 
    cp -p /lfs/h1/ops/prod/com/godas/v1.1/godas2.20171017/restart.002017.10.03.dta /lfs/h1/ops/prod/com/godas/v1.1/godas2.20171017/restart.002017.10.03.dta.org
    cp -p /lfs/h1/ops/prod/com/godas/v1.1/godas2.20171017/time_mean.002017.10.03.nc /lfs/h1/ops/prod/com/godas/v1.1/godas2.20171017/time_mean.002017.10.03.nc.org
    cp -p /lfs/h1/ops/prod/com/godas/v1.1/godas.20171017/restart.002017.10.03.dta /lfs/h1/ops/prod/com/godas/v1.1/godas2.20171017/restart.002017.10.03.dta
    cp -p /lfs/h1/ops/prod/com/godas/v1.1/godas.20171017/time_mean.002017.10.03.nc /lfs/h1/ops/prod/com/godas/v1.1/godas2.20171017/time_mean.002017.10.03.nc
3). If rerun godas2_post job successfully, then send email to SPA and GODAS developer for the issue.
4). If rerun godas2_post job failed, then call on-call SPA for further investigation.

=='''SWMF '''==
'''Added 03/15/2016'''<br>
''Minor update 10/16/2023''
''Minor update 03/28/2024''

The SWMF family jobs do not create working directories, so there in nothing to save if a failure occurs.

swmf_master and swmf_cleanup can be restarted like other production jobs, but swmf_swmf  MUST BE RESTARTED BY EXECUTING SWMF_MASTER (wait several seconds if swmf_master is currently running or suspend it during editing) with one of the two options set in the ecFlow script via one-time edit feature of ecflowview for swmf_master in the '''ecf user variables''' section under '''Edit''' tab:

1) <font color="green">RESTART:NO =</font> <font color="blue">YES</font>  (try this first ''unless swmf_swmf was killed due to exceeding wall clock or is significantly delayed.  see comment a few lines down''), or

2) <font color="green">COLDSTART:NO =</font> <font color="blue">YES</font>  (try this if swmf_swmf keeps failing with option 1)

Option 2) should always be chosen <font color="red">if <b>swmf_swmf</b> was killed due to exceeding the wall-clock limit</font> or <font color="red">if the forecast is currently significantly delayed (more than an hour)</font>.  To check the delay, compare the timestamps for "IMF.dat" and "PROGRESS" in the label of /prod/swmf/jswmf_info on ecflowview, as in this example:

'''IMF.dat''': SW arrival: 2016-06-07 '''18:43:41'''

'''PROGRESS''': 2016-06-07 '''18:42:00'''

Here, the forecast is only between 1 and 2 minutes behind the input data, which is normal.

Never <font size="3" color="red">EXECUTE</font> swmf_master with one of the above options when swmf_swmf is still running.  If swmf_swmf must be restarted and/or coldstarted for any reason, kill it first.

See ecFlow manual tabs for swmf_swmf or swmf_master if more information is required.

'''ON-DEMAND COLDSTART''': If a coldstart is requested by SWPC and the swmf_swmf job is still running, kill it from ecFlow first and then follow the above procedure (option 2 with export  COLDSTART=YES)

=='''Procedure to recover rap_forecast failure (rapv5)'''==

'''Added 06/28/2019'''
'''Modified 07/23/2019'''
'''Modified 07/09/2021'''

'''Modified 07/28/2022'''

'''NOTE: Do following as ops.prod'''

If rap_forecast failed as segfault or no obvious reason and simple rerun doesn't fix problem, try following methods to recover. In the mean time, contact developer to trouble shoot root cause.  NOTE the partial cycle runs (jobs under pcyc family) can be set to complete if they do not run through with any of these special procedures, but should be done as a last resort.  09z and 21z rap have trigger dependencies on pcyc and could be delayed if pcyc families are not complete.

Always save forecast and analysis working directories first
 
  sudo -u ops.prod -i
  cd  /lfs/f1/ops/prod/tmp/
  mv rap_fcst_prod_$cyc rap_fcst_prod_$cyc.FAILED.$PDY
  mv rap_anl_prod_$cyc rap_anl_prod_$cyc.FAILED.$PDY

'''''Method 1: Try to use different boundary condition file.'''''
  mv  /lfs/h1/ops/prod/com/rap/v5.1/rap.YYYYMMDD/rap.tHHz.wrfbdy  /lfs/h1/ops/prod/com/rap/v5.1/rap.YYYYMMDD/rap.tHHz.wrfbdy.BAD
Find which raw boundary file you need to copy in the standard output file. The first one in nwges directory is the file you need to copy to com directory.

For example:

  $ grep wrfbdy_d01 /lfs/h1/ops/prod/output/20220727/rap_updatebc_17* |grep cp
  /lfs/h1/ops/prod/output/20220727/rap_updatebc_17.o289745:16.726 + cp '''''/lfs/h1/ops/prod/com/rap/v5.1/nwges/rapbc/wrfbdy_d01.201906271500''''' wrfbdy_d01
  /lfs/h1/ops/prod/output/20220727/rap_updatebc_17.o289745:32.079 + cp wrfbdy_d01 /lfs/h1/ops/prod/com/rap/v5.1/rap.20190627/rap.t17z.wrfbdy

You should do
  cp '''''/lfs/h1/ops/prod/com/rap/v5.1/nwges/rapbc/wrfbdy_d01.201906271500''''' /lfs/h1/ops/prod/com/rap/v5.1/rap.20190627/rap.t17z.wrfbdy

Rerun rap_forecast job.

'''''Method 2: Change initial guess condition.''''' 
  mv //lfs/h1/ops/prod/com/rap/v5.1/nwges/rapges/rap_YYYYMMDDHHm1f001 /lfs/h1/ops/prod/com/rap/v5.1/nwges/rapges/rap_YYYYMMDDHHm1f001.HOLD  
For example: If rap_forecast_15 fails, you should do
  mv '''/lfs/h1/ops/prod/com/rap/v5.1/nwges/rapges/rap_YYYYMMDD14f001''' /lfs/h1/ops/prod/com/rap/v5.1/nwges/rapges/rap_YYYYMMDD14f001.HOLD

Rerun from rap_analysis job

'''''Method 3: Rerun from top rap_dump job'''''

''* FULL CYCLE:''
  sudo -u ops.prod -i

  cd /lfs/h1/ops/prod/com/rap/v5.1/rap.$PDY
  mkdir -m 775 hold_${cyc}z
  mv rap.t${cyc}z.* hold_${cyc}z
  
Rerun from rap_dump job

''* PARCIAL CYCLE:'' 

  sudo -u ops.prod -i

  cd /lfs/h1/ops/prod/com/rap/v5.1/rap_p.$PDY
  mkdir -m 775 hold_${cyc}z
  mv rap_p.t${cyc}z.* hold_${cyc}z

  cd /lfs/f1/ops/prod/tmp
  mv rap_fcst_pcyc_prod_$cyc rap_fcst_pcyc_prod_$cyc.$PDY
  mv rap_anl_pcyc_prod_$cyc rap_anl_pcyc_prod_$cyc.$PDY
  
Rerun rap partial cycle from rap_dump_pcyc

==''' Blend '''==
===''' blend_prep_interpolate_model or blend_prep_model_wx failure'''===
'''Added 07/29/2020'''

'''Updated 07/29/2022'''

* If job blend_prep_interpolate_${model} fails
If job blend_prep_interpolate_${model} fails, it most likely due to upstream job blend_prep_${model}_wx generates corrupt *grd_sq files. You need to move away those bad *grd_sq files and rerun blend_prep_${model}_wx job, then rerun blend_prep_interpolate_${model} job.

Find what *grd_sq files need to move away:

Check blend_prep_${model}_wx job's standard output, search for "blend_prep_${model}_wx", the previous line before this will include path and filename for one region. you want to move away all domain's *grd_sq files under that directory.

For example, blend_prep_interpolate_naml_15 failed on 20200407 due to nam ran late. Check blend_prep_naml_wx output, you should find

 1 + '[' -s /lfs/h1/ops/prod/com/blend/v4.0/blend.20200407/12/modeldata/blend.t12z.namh_wx_prep.20200407.ak.grd_sq ']'
 1 + echo 'export process_namh_wx_ak="y"'

Move /lfs/h1/ops/prod/com/blend/v4.0/12/modeldata/blend.t12z.namh_wx_prep.20200407.*.grd_sq away, rerun blend_prep_naml_wx job then rerun blend_prep_interpolate_naml job

*If blend_prep_${model}_wx fails
If blend_prep_${model}_wx fails, check if *grd_sq file already generated by same method above, if not just rerun, otherwise remove *grd_sq file and rerun.

<!--
===''' jblend_prep_mrms failure'''===
'''Updated 03/23/2021'''

'''Updated 07/28/2022'''

If job /prod/primary/06/blend/update/jblend_prep_mrms fails, it is most likely due the MRMS data outage, for example of the error message " FATAL ERROR: blend.t01z.mrms_prepdates.20201208.co.grd_sq is missing or was not copied successfully., ERROR IN itdlp RETURN CODE 0". Please follow the instructions below - 

  cd /lfs/h1/ops/prod/packages/blend.v4.?.? ## cd to current prod blend package, check blend_ver from ecFlow UI /prod/ suite
  cp -p scripts/exblend_prep_mrms_co_hourly.sh scripts/exblend_prep_mrms_co_hourly.sh.org
  cp scripts/exblend_prep_mrms_co_hourly.sh.mrmsfix.20210323 scripts/exblend_prep_mrms_co_hourly.sh
  cp -p scripts/exblend_update.sh scripts/exblend_update.sh.org
  cp scripts/exblend_update.sh.mrmsfix.20210323 scripts/exblend_update.sh
then rerun the job and revert the script back after mrms job and jblend_update are complete.

* If there are only few cycles of MRMS data missing, then 
  cd /lfs/h1/ops/prod/packages/blend.v4.?.?     ## cd to the latest MRMS nwprod pacakge
  cp -p scripts/exblend_prep_mrms_co_hourly.sh scripts/exblend_prep_mrms_co_hourly.sh.org
  cp scripts/exblend_prep_mrms_co_hourly.sh.fix.miss.mrms scripts/exblend_prep_mrms_co_hourly.sh
  then rerun the job and revert the script back when job run complete

* If all 24 hours cycles of MRMS data are missing, then
  cp -p scripts/exblend_prep_mrms_co_hourly.sh scripts/exblend_prep_mrms_co_hourly.sh.org
  cp -p scripts/exblend_update.sh  scripts/exblend_update.sh.org
  cp scripts/exblend_prep_mrms_co_hourly.sh.fix.miss.all.mrms scripts/exblend_prep_mrms_co_hourly.sh
  cp scripts/exblend_update.sh.fix.miss.all.mrms scripts/exblend_update.sh
  then rerun blend prep mrms job and run blend update job, revert the scripts back when jobs run complete

* If job fails due to corrupt MRMS input data, with such "IPOLATES error" or "ERROR IN wgrib2 RETURN CODE 8", then
  cd /lfs/h1/ops/prod/packages/blend.v4.?.?     ## cd to the latest MRMS nwprod pacakge
  cp -p scripts/exblend_prep_mrms_co_hourly.sh scripts/exblend_prep_mrms_co_hourly.sh.org
  cp scripts/exblend_prep_mrms_co_hourly.sh.wgrib2.check scripts/exblend_prep_mrms_co_hourly.sh
  then rerun the job and revert the script back when job run complete
-->

* In case the jobs still failed from the above instructions, please call on call SPA.

=='''Problems with FNMOC input data'''==
'''Added 09/17/2020'''

'''Added 07/28/2022'''

FNMOC sent small/incomplete files for navgem and half degree ensemble OCN files (US058GMET-OPSbd2.NAVGEM and ENSEMBLE.OCN.fcst*) causing issues with NBM while other models skipped these problematic files.

Symptoms include failure of jblend_prep_navgemd_wx or blend_prep_navgeme_sigwv and downstream blend_prdgen tasks

Error in the prep job looks like this:
    failed, ERROR IN grb2index RETURN CODE 1

Occasionally, we receive only one or two small files from FNMOC that can be moved out of the way. In order to determine if the problem is a single file or many of them you will need to check the data in DCOM to determine what data is impacted.  Doing a long listing (ls -lrt) of the directory (Ex /lfs/h1/ops/prod/dcom/navgem) will tell you if any file is much smaller than the others. The following procedure is recommended in cases where it appears all or most of the incoming data appear to be problematic and is causing failures.

*In this case the small files were passing initial validity checks in NBM, but were missing critical variables to be processed.  If it is not possible to turn off the bad input source, the SOS can modify the version file on wcoss to point the input here to a dummy source by doing the following as user ops.prod on the prod machine:
    cd /lfs/h1/ops/prod/packages/blend.vX.X.X/versions
    vi run.ver

Add the following at the end:
    export COMINnavgeme=/lfs/h1/ops/prod/dcom
    export COMINnavgemd=/lfs/h1/ops/prod/dcom
    export COMINnavd=/lfs/h1/ops/prod/dcom
    export COMINfens=/lfs/h1/ops/prod/dcom

Rerun any failed jobs to use the new version file and effectively exclude 
the input directory for FNMOC.  Missing this data of opportunity will allow 
the jobs to run through without data.

<!-- 
<strike>=='''Procedure to  collect data for hung jobs on WCOSS '''==
'''Updated on 09/30/2020: Obsolete phase2 procedure.''' Will update it if we find the parallel debugger for Dell or Cray (equivalent to "pdb -a" on phase2 IBM)

'''Added 02/14/2017'''

'''For a hung POE job on WCOSS'''

   1) Identify the head node of the POE job (JOBID is the LSF job number, OUTPUT is the job standard output file):
     bjobs JOBID   (look at the first entry in column "EXEC_HOST")
     or:
     grep "f>" OUTPUT

   2) Start creating the session log:
      script my_hung_job.log

   3) Switch to nwprod and ssh into the job's head node:
      ssh g27c11f   (for example)

   4) Start IBM's parallel debugger:
      pdb -a
      If there is an error message, the hanging job is not a POE job (or there are more than one POE jobs present) - do steps 7 and 8.

   5) Enter pdb subcommand: "where"

   6) Exit debugger: "quit"

   7) Log out of the node: "exit"

   8) Stop the session log: "exit"

   9) Verify contents of the session log: "view my_hung_job.log"

   


'''Collecting debug information for hung GEMPAK jobs '''


If you see a GEMPAK job in a hung state, please follow these steps to collect information:

  1) Identify the node(s) that the job is running on (JOBID is the LSF job number, OUTPUT is the job standard output file):
     bjobs JOBID   (look at the column "EXEC_HOST")
     or:
     grep "host(s)" OUTPUT

  2) Switch to nwprod and ssh onto each node the job is running on.

  3) On each node, grab the process ids of all the nagrib2 processes running and generate core files for each:
     allmypids=`ps -elf | grep nagrib2 | grep -v "poe" | grep -v "grep" | awk ' {print $4} ' `
     for i in $allmypids; do  gcore  -o  /ptmpp1/nwprod/core.`hostname -s`  $i;  done
</strike>
-->

=='''URMA minT/maxT failures'''==

Updated: Feb 12, 2016

From Steven Levine:
In lines 170-183 of exurma_getmintbg.sh and exurma_getmaxtbg.sh, several cpfs statements (one for each domain) are used to generate what can be considered "template" grids to put the maxT guess on.  The source files are previous URMA guess grib2 files, and the script is hard-coded to look for the guess files from 08Z/20Z. Because of these cpfs statements, the job will fail if any of those 08Z/20Z guess files are missing.  However we really only need the grid specs from the grib2 files and those don't change from hour to hour.  So if the job fails because the 08Z/20Z guess files are missing for whatever reason, you can simply re-run the job but use an URMA guess file (2dvarges) from the same domain from another cycle in its place.  If for whatever reason those are not available, you should also be able to use (in order of priority) an URMA analysis file (2dvaranl) from the same domain, or an RTMA guess (2dvarges) or analysis (2dvaranl) grib2 file.

exurma_getmaxbg.sh and exurma_getminbg.sh both rely on pulling previous URMA analysis (2dvaranl) and guess (2dvarges) grib2 files.  The script looks for the guess file and simply skips the cycle if this file is missing.  If only one cycle is missing, the script will warn, but the job will complete.  However, if many cycles are missing, the executable/binary may warn that the file contains missing values, and that this may cause a GSI failure for the 08Z/20Z cycle when the analysis is run: "WARNING: MISSING/INVALID VALUES IN FINAL MAX!  GSI MAY FAIL!"  Whether this happens depends on which cycles are missing.  If and only if this particular warning message appears: I would suggest that you re-run the job, but use RTMA files (if they are available) instead of URMA files.  This can be done by changing the values in variable $run in lines 81-118 of either ex-script.  For each value, just replace "ur" with "rt".  Do not change the $NET variable in JURMA_MAXT_PREP or JURMA_MINT_PREP as the change won't carry over easily and this risks the loss of observation data.  If a warning message comes up that does not mention "GSI MAY FAIL," then there is no need to change or re-run anything.


==''' HMON '''==
==='''HMON fall back instruction'''===
 
'''Initial entry: Aug 2, 2017'''

'''Updated: Dec 3, 2020'''  


'''Updated: July 29, 2022'''  

- Notes: please check the failed job output and logs in working directory first, if suspect it is related to system issue, then try rerun the job first.

1.	HYCOM initialization (hycominit1 or hycominit2) fails
   1).	set both hycom_init1 and hycom_init2 job to complete
   2).	switch coupled forecast to noncoupled forecast (clear run_couple flag for job jhmon_launch on ecflow_ui, set run_noncouple flag)

2. FORECAST fails
 
 Step 1. If coupled forecast fail, killed remaining active jobs, clear run_couple flag for job jhmon_launch on ecflow_ui, set run_noncouple flag, requeue forecast and post family to run noncoupled mode.
 Step 2. If noncoupled forecast fails for the storm (says $storm),  
   1). Under the COMOUT directory (eg. /lfs/h1/ops/prod/com/hmon/v3.2/hmon.20170801/18) , do following for the failed storm $storm only
    mkdir save_orig_nemsio  
    cp -p $storm*.input_domain_0?_nemsio save_orig_nemsio/
  
    # copy the $storm*.input_domain_0?_newsio_nps file to $storm*.input_domain_0?_nemsio
    $storm*.input_domain_01_nemsio_nps to $storm*.input_domain_01_nemsio 
    $storm*.input_domain_02_nemsio_nps to $storm*.input_domain_02_nemsio 
    $storm*.input_domain_03_nemsio_nps to $storm*.input_domain_03_nemsio
    
    (notes: to find the corresponding storm name, check the label in jhmon_launch job from the ecflow graphic) 
     
   2). Also, change configure files in working directory, use large diffusion
    change  “smag2:   0.2”  to “smag2:   0.5”  in 
    "configure_file_03.in" and "configure_file_02.in" which are under forecast sub-working directory, eg. hmon1_18_prod/forecast/.
   3). Then resubmit the noncouple forecast job.

==='''HMON forecast jobs failure due to NHC change storm name too late'''===

'''Background:''' If NHC change storm name for the current cycle too late: later than $cyc +2:40, it would cause the storm name in message and gfs tcvital mismatched, and cause hmon forecast job failure. This storm name change usually happens when NHC update the storm name to change from unnamed storm to named storm, or they revert the change back from named storm to number. This causes the hycom_init and forecast create/expect mismatched name files.

'''Symptom:''' Check if hmon_couple_forecast_$cyc fails with error “OSError: [Errno 2] No such file or directory” such as following:
hmon_couple_forecast_18 (08/14/2020)
“OSError: [Errno 2] No such file or directory: '/lfs/h1/ops/prod/com/hmon/v3.2/hmon.20200814/18/ten10e.2020081418.rtofs_hep20.restart.a' “

'''Procedure:'''

1.check to see if the storm name change is between number name or real storm name:
(If you know the name it looks for is an incorrect spelling storm name, go to #2.

 a).  check the storm name in corresponding message in the failed model input directory: 
/lfs/h1/ops/prod/com/hwrf/v13.2/inphmon/message? 

For example:  hmon2 job fails

cat /lfs/h1/ops/prod/com/hwrf/v13.2/inphmon/message2

''NHC  10E TEN       200814 1800 135N 1326W 250 031 1004 1008 0222 15 056 -999 -999 -999 -999 S -999 -999 -999 -999 72 145N 1347W -999 -999 -999 -999''
 
 b). Check the last entry of the storm ID for that cycle in gfs tcvital file: /lfs/h1/ops/prod/com/gfs/v16.2/syndat/syndat_tcvitals.2020

grep “${YYMMDD} ${cyc}” /lfs/h1/ops/prod/com/gfs/v16.2/syndat/syndat_tcvitals.2020|grep –i $stormID|tail -1

For example: 

grep "20200814 18" /lfs/h1/ops/prod/com/gfs/v16.2/syndat/syndat_tcvitals.2020|grep -i 10e|tail -1

''“NHC  10E FAUSTO    20200814 1800 135N 1326W 250 031 1003 1008 0222 18 056 -999 0056 -999 -999 S -999 -999 -999 -999 72 145N 1347W -999 -999 -999 -999”''

 c). Create another set of files with other name in com
In above example the storm names was unmatched and changed from named storm (Fausto) back to number (ten) for current cycle 18Z in gfs tcvital, that cause hmon forecast job failure,  

The work around is creating another set of files for other storm name that is missing

For example:

cd /lfs/h1/ops/prod/com/hmon/v3.2/hmon.20200814/18

for file in `ls fausto10e*`; do newName=`echo $file|sed "s/fausto/ten/"`; cp -p $file $newName; done
 d).Then restart the failed hmon forecast job

2. If the unmatched storm names is because the name in tcvital is incorrect spelled. Need to update the gfs tcvital file to correct the name and restart the hmon for that storm from top.
In this case, it may cause hwrf failure as well. Please see [[hwrf special procedure #2:http://www2.pmb.ncep.noaa.gov/wiki/index.php/Special_Procedures#HWRF_ENSDA_job_failure]] for more detail.


==''' CFS_HUR '''==
''   Updated 2023/07/05  ''

===''' jcfs_hur_forecast job fails due to model instability '''===

*To determine if the failure is due to model instability look for the following message inside the excfs_fcst.sh.out file in the working directory
 UNPHYSICAL MAXIMUM SPEED   1363.27840150132       me=         190
 CALL stop mpi_quit            7

* or failed with err=143 at excfs_fcst.sh.out.???? file and see the following error message from OUTPUT.????? or excfs_fcst.sh.err.???? in the working dir -
 nid001194.dogwood.wcoss2.ncep.noaa.gov: rank 102 died from signal 11 and dumped core

*If this messsage exists please do the following to run with a reduced timestep (DELTIM=150 instead of 300)
**On ecFlow, click on the failed forecast task, jcfs_hur_forecast
**On ecFlow info panel, click "Edit" tab, change DELTIM 300 to 150, click "Submit" to rerun job
**check the rerun job logfile to ensure "DELTIM=150"
**Requeue the jcfs_hur_post job if it completed (it may complete even if progress is not 100)


*If rerun with a reduced timestep (DELTIM=150 instead of 300) as above still fails with err=143, then
**copy the cfs_hur.recovery  stamp.cfs_hur to stamp.cfs_hur.BAD as following example - 
 cd /lfs/h1/ops/prod/com/cfs_hur/v2.3/cfs_hur.20230704/recovery/cfs_hur.recovery/00/cfs_m01/
 cp stamp.cfs_hur stamp.cfs_hur.BAD
**edit the stamp.cfs_hur to previous cycle, such as following example -
 from "2023070400 2024013000 2024050100 2023 2023 t00z" to "2023070400 2024012000 2024050100 2023 2023 t00z"
**On ecFlow jcfs_hus_forecast job info panel, "Edit" tab, change DELTIM 300 to 150, click "Submit" to rerun job
**check the rerun job logfile to ensure "DELTIM=150"
**it will take ~40 min to pass the failure point

==''' CFS '''==
''   Updated 2021/08/20  '''

===''' CFS forecast job fails without apparent issue '''===

*If cfs_forecast failed without apparent reason and rerun failed on the same point, it may due to model instability issue. Please change DELTIM=600 to DELTIM=450 or 300 in JCFS_FORECAST job and rerun. Then revert J-job script after job completes.

===''' CFS forecast/post job recovery due to corrupt file ''' ===

*If in case a file is corrupted or incomplete for the FORECAST job for a specific hour, you can always rerun it by changing the 2nd parameter in stamp.cfs file under the RECOVERY directory to the previous restart time for that member. The restart files are written out every 360 hours.
  For example, if the file sigf1220 is corrupted for cfs_forecast_m1_00 on 20171226. 
  You need restart from 960 hour, then you can following command to find restart time:
         $ module load prod_util/2.0.12
         $ $NDATE 960 2020010812
           2020021712

  Change 2nd parameter to 2020021712 in /lfs/h1/ops/prod/com/cfs/v2.3/cfs.20200108/recovery/cfs.recovery/12/cfs_m01/stamp.cfs and rerun.

*If in case a file is corrupted or incomplete for the POST job for a specific hour, you can rerun that job by renaming the “done” file to “post_def” (please use “move” instead of “copy” to retain the time stamp of the file) file that contains that hour in the POSTDEFS directory. 
  For example, if file “pgbf1220” is corrupted for member 1 at 12Z cycle for PDY=20180512 
  You should move “done00.2020010812-1080-1440” to “post_def00.2020010812-1080-1440” under /lfs/h1/ops/prod/com/cfs/v2.3/cfs.20200108/recovery/cfs.defines/12/cfs_m01/ directory
  to allow the POST job to regenerate the “pgbf1220” file.

===''' Procedure to reset ocean initial states of CFSV2 '''===

Set a date that both convenient to you and developer for implementation. Developer usually will get file prepared the day before implementation.

The file need to be replaced after 06z  cfs_cdas_ocnanal job completes and before cfs_cdas_forecast job starts, which usually around 1200Z to 1230Z.

Do following commands to re-initialize the CFSV2 ocean states:

  <code>mv /lfs/h1/ops/prod/com/cfs/v2.3/cdas.YYYYMMDD/cdas1.t06z.ocnanl.tar /lfs/h1/ops/prod/com/cdas/v1.2//cdas.YYYYMMDD/cdas1.t06z.ocnanl.tar.BAD</code>
  <code>mv /lfs/h1/ops/prod/com/cdas/v1.2/cdas.YYYYMMDD/cdas1.t06z.ocnanl.tar /lfs/h1/ops/prod/com/cdas/v1.2/cdas.YYYYMMDD/cdas1.t06z.ocnanl.tar.BAD</code>
  <code>cp $DEVELOPER_PATH/cdas1.t06z.ocnanl.tar /lfs/h1/ops/prod/com/cdas/v1.2/cdas.YYYYMMDD/. </code>
  <code>cp $DEVELOPER_PATH/cdas1.t06z.ocnanl.tar //lfs/h1/ops/prod/com/cdas/v1.2/cdas.YYYYMMDD/. </code>

==''' Manually adding HWRF/HMON storm '''==
'''   Updated 2022/08/22  '''

<font color="red">Note that this process is now defunct.</font color="red"> SDM and SOS: please reference guidance in SDM/SOS news update on 2021/05/20: we should stop doing manual inut of JTWC data, JTWC should use EDIS as backup method to disseminate their tcvitals file.

'''   Updated 2021/01/27  '''

* In the event that JTWC can't send their vitals data here is the special procedure to take the file via email and successfully put it onto WCOSS -
** '''NOTE: Replace YYYYMMDD and YYYYMMDDCC with the appropriate year, month, day and cycle in all instances below...'''
** '''NOTE ALSO:  Do the following on <u>both</u> mars and venus'''
** login to the WCOSS dbnet node (mars: dbnet_prodm.ncep.noaa.gov <u>'''and'''</u> venus: dbnet_prodv.ncep.noaa.gov) and sudo to user dbnet
** vi a text file in a tmp directory called jtwc_YYYYMMDDCC.txt
** copy/paste the JTWC tcvitals emailed data into it
** cat jtwc_YYYYMMDDCC.txt >> /lfs/h1/ops/prod/dcom/YYYYMMDD/wtxtbul/tropcyc (The double redirect is important not to overwrite an existing data set)
** $DBNROOT/user/hwrf_getjtbul.py /lfs/h1/ops/prod/dcom/YYYYMMDD/wtxtbul/storm_data/
** Data should now successfully be in: /lfs/h1/ops/prod/dcom/YYYYMMDD/wtxtbul/storm_data/storm1

* A good JWTC tcvitals data in /lfs/h1/ops/prod/dcom/YYYYMMDD/wtxtbul/tropcyc file should have two parts of tcvital data for each storm as following example, if either part is missing, please contact JTWC -
   ATXX01 PGTW 152006
   RSMC SID NAME      YYYYMMDD HHMM LAT  LONG  DIR SPD PCEN PENV RMAX
                                    *10  *10   DEG M/S HPA  HPA  KM
                                                   *10
   <font color="blue">JTWC 26W MANGKHUT  20180915 1800 198N 1169E 295 067 0956 0999 0417</font color="blue">
   <font color="green">JTWC 01S ONE       20180915 1800 106S 0689E 260 052 1006 1012 0259</font color="green">
   RSMC SID NAME      YYYYMMDD HHMM VM RMW 15NE 15SE 15SW 15NW D
                                    MS KM  KM   KM   KM   KM
   <font color="blue">JTWC 26W MANGKHUT  20180915 1800 46 037 0454 0352 0306 0417 D</font color="blue">
   <font color="green">JTWC 01S ONE       20180915 1800 20 046 0037 0065 0148 0056 M</font color="green">


* Sample of /lfs/h1/ops/prod/dcom/YYYYMMDD/wtxtbul/storm_data/storm1 file shown as below -
** /lfs/h1/ops/prod/dcom/20180915/wtxtbul/storm_data/storm1
   <font color="blue">JTWC 26W MANGKHUT  20180915 1800 198N 1169E 295 067 0956 0999 0417 46 037 0454 0352 0306 0417 D</font color="blue">

**  /lfs/h1/ops/prod/dcom/20180915/wtxtbul/storm_data/storm2
   <font color="green">JTWC 01S ONE       20180915 1800 106S 0689E 260 052 1006 1012 0259 20 046 0037 0065 0148 0056 M</font color="green">

==''' jnaefs_prob_avgspr failure '''==

Updated: March 27 2020

If the /prod/primary/XX/naefs/v6.1/naefs/jnaefs_prob_avgspr job fails with err=174, turn off the use of CMC bias-corrected ensemble files by using the edit feature of ecFlow 
and temporarily adding the following line:

export COMINCMC=/lfs/h1/ops/prod/dcom/20220727/wgrbbul/cmcensbc_gb2

before the "# CALL executable job script here" line in the ecFlow script for the job.

==''' radar_reflectivity_ref2grb failure '''==

Updated:02/25/2019

In the event of radar_reflectivity_ref2grb job failed and you see similar error as following from the job output: 

<code>"FATAL ERROR: the number of SRC tiles is not 8 and ref2grb not start"</code>

then just '''re-queue the job'''.  ''(This job has cron triggers and re-queuing helps avoid missed time slots)''

EMC developer is working onto update the radar_level2 decoder to feed more input for the radar_reflectivity jobs.

=='''LMP'''==
''Updated: 07/05/2023''
==='''lmp_1hcnvltg_mrmsprep failure'''===

If lmp_1hcnvltg_mrmsprep fails and output file contains information such as:

 *********************************************************************************************************************
 * No files match /lfs/h1/ops/prod/dcom/ldmdata/obs/upperair/mrms/...
 * If this MRMS data will not be backfilled in the near future, you may set the lmp_1hcnvltg_mrmsprep job to complete.

Follow the instructions in that message regarding setting the listed jobs to complete '''''after they abort'''''.
 *   - lmp_1hcnvltg_radltgprep
 *   - lmp_1hcnvltg_fcst
 *   - cnv/lmp_1hcnvltg_prdgen
 *   - ltg/lmp_1hcnvltg_prdgen
 *   - pop/lmp_pop_blmpfcst
 *   - pop/lmp_pop_meldfcst
 *   - pop/lmp_pop_prdgen
 *   - lmp_prdgen
 *   - lmp_post_web

Also have SDM inform IDP of MRMS outage.

===''' lmp_akcnvltg_mrmsprep failure '''===

If lmp_akcnvltg_mrmsprep fails and output file contains information such as:

 *********************************************************************************************************************
 * No files match /lfs/h1/ops/prod/dcom/ldmdata/obs/upperair/mrms/...
 * If this MRMS data will not be backfilled in the near future, you may set the lmp_akcnvltg_mrmsprep job to complete.

Follow the instructions in that message regarding setting the listed jobs to complete '''''after they abort'''''.
 *  - lmp_akcnvltg_radltgprep
 *  - lmp_akcnvltg_blmpfcst
 *  - lmp_akcnvltg_meldfcst
 *  - lmp_akcnvltg_prdgen

Also have SDM inform IDP of MRMS outage.

===''' lmp_*_radltgprep failure '''===

lmp_*_radltgprep could fail even when lmp_*_mrmsprep completes normally. The output would indicate missing MRMS data as shown below. 
  **** IN RATLGRD, FOR VARIABLE  1 -  66.27% OF THE MRMS DATA ARE MISSING.  THIS
  WILL BE TREATED AS A FATAL ERROR.  STOP 305

Please follow the instructions as lmp_*_mrmsprep failure to set downstream jobs to complete. Again, set to complete ONLY '''''after they abort'''''.

Also have SDM inform IDP of MRMS outage.

=='''NLDAS'''==
==='''nldas_prep failure '''===
''Updated 7/5/2023''

If jnldas_prep fails with error such as:

<code>forrtl: severe (36): attempt to access non-existent record, unit 38, file /lfs/f1/ops/prod/tmp/nldas_prep_12.3582456/./CMORPH/201906/advt-8km-intrp-prim-sat-spat-2lag-2.5+5dovlp8kmIR-2019061618</code>

* Check output for the dcom/*/wgrbbul/cpc_rcdas/ dated directories used.
* In those dcom directories, look for any CMORPH_8KM-30MIN_* files that are shorter than others.  ''(As of this update, all such files available are 48955512 bytes).''
* Rename suspect corrupt files (eg, append ".BAD")  and rerun.
* Ask DataFlow '''''(via email)''''' to notify CMORPH provider (CPC) of corrupt data so that fresh data might be made available for subsequent runs. ''(These data are used for several days)''.


''This entry originally contained an example for a 0-byte files.  The NLDAS developers later added logic to skip 0-byte files but it's not known if they made changes to handle corrupt files.''<br>
[http://www2.spa.ncep.noaa.gov/bugzilla/show_bug.cgi?id=801 Bugzilla 801 "NLDAS handling of corrupt input files"]

== '''NWM (National Water Model)''' ==
==='''jrun_history_nwm failure '''===
''Added 08/15/2019''

If jrun_history_nwm fails due to failure to open a forcing_analysis_assim_extend.tar.idx file and you see a few lines above:<br>
<code>INFO: refusing to create empty archive</code><br>
check the jnwm_forcing_analysis_assim_extend output ''for the date being archived'' for indication that it could not generate products due to lack of input data and/or check for an email sent to the SDM and SPA's that day with subject "NWM Analysis extended forcing" stating the same. 

In such cases, set jrun_history_nwm complete and note in spalog.

==='''Procedure to recover from a nwm_anal_assim job failure '''===
'''Added 01/10/2017'''

'''Determine the error type'''

  Examine the nwm_anal_assim job error logs (/lfs/f1/ops/prod/tmp/nwm_anal_assim_??.$pid/logs/Anal_Assim_OUTPUT_YYYYMMDDCC.?????), 
  look for error in log showing unrealistic forcing data value (look for a message like “SWDOWN*FVEG =  1.1112972E+20”
  the number would be different for each failure but would still be unrealistically large, greater than ~1500

'''Recover Procedure'''

The basic strategy will be to rewind to go back to the cycle before the failure, clean out any leftover intermediate files and directories associated with the failed cycle, and then resubmit the forcing and modeling jobs.

For example, if it is determined that the analysis model cycle at 20161213 17Z failed due to bad forcing data the following recovery procedure could be followed:

Save the nwges forcing data. Clean/rename the intermediate files related to both the previous and current cycles of the short range forcing job, in /lfs/h1/ops/prod/com/nwm/v2.2/nwm.20161213/nwges/nwm_forcing/hrrr_out.HRRR-wrfprs/   	

  cd /lfs/h1/ops/prod/com/nwm/v2.2/nwm.20161213
  cp -pr nwm.20161213 nwm.20161213.orig

  cd /lfs/h1/ops/prod/com/nwm/v2.2//nwm.20161213/nwges/nwm/nwm_fe/hrrr_out.HRRR-wrfprs/
  mkdir save_failedRun
  mv 2016121316_orig  save_failedRun/  → This is the directory for the previous cycle
  mv 2016121316.nc    save_failedRun/  → This is the filename for the previous cycle
  mv 2016121317_orig  save_failedRun/  → This is the directory for the current cycle
  mv 2016121317.nc    save_failedRun/  → This is the filename for the current cycle

Rerun previous short range forcing job and failed analysis forcing job

  Rerun /prod/primary/12/nwm/v2.2/16z/conus/jnwm_forcing_short_range job for 20161213 16Z (previous cycle)
  Rerun /prod/primary/12/nwm/v2.2/17z/conus/jnwm_forcing_analysis_assim job for 20161213 17Z (current cycle)
  Rerun /prod/primary/12/nwm/v2.2/17z/conus/jnwm_analysis_assim job for 20161213 17Z (current cycle)
  After start the rerun of the 17Z jnwm_analysis_assim, rerun /prod/primary/12/nwm/v2.2/17z/conus/jnwm_forcing_short_range for 20161213 17Z (current cycle).


== '''update_ecfnets''' ==
Updated on 09/30/2020, change the reference from phase1/2 to Dell.
The update_ecfnets task sync's content in /ecf/ecfnets from the active ecflow server to the alternate ecflow servers in sequence.  If the task fails, it may be due to an unacceptable error when rsync'ing to any of the servers.  An rsync code of 23 ''(some files/attrs were not transferred)'' is an acceptable error for this task, so that error can be ignored.  The task also produces '''''alot''''' of output so it's hard to scroll thru and find the real cause of the failure.  The following can be used to weed out the noise:
   egrep -v "^scripts|^output|^submit|^cannot delete non-empty dir|^rsync: failed to set (times|permissions)" /ecf/ecfnets/output/prod/admin/update_ecfnets.1 | more

The above command produced the following output after recently failed run 
(notes on 09/30/2020: the failed run was actually happened on 2019/10/30)

  Wed Sep 30 18:00:01 UTC 2020
  ==============================
  Transferring to host 192.58.151.21
  sending incremental file list
  file has vanished: "/ecf/ecfnets/output/prod/transfer/wcoss_1/hrrr/hrrr_conus.1"
  deleting output/prod/transfer/wcoss_1/hrrr/hrrr_conus.1
  IO error encountered -- skipping file deletion
  
  sent 3849727 bytes  received 90680 bytes  716437.64 bytes/sec
  total size is 220526397  speedup is 55.97
  rsync warning: some files vanished before they could be transferred (code 24) at main.c(1039) [sender=3.0.6]
  ERROR:  rsync failed with code 24
  ==============================
  Transferring to host 192.58.151.21
  sending incremental file list
  
  sent 3864316 bytes  received 92388 bytes  376828.95 bytes/sec
  total size is 220670283  speedup is 55.77
  rsync error: some files/attrs were not transferred (see previous errors) (code 23) at main.c(1039) [sender=3.0.6]
  WARNING:  rsync failed with code 23
   

With the trimmed down output you can see the cause of the failure: A file which existed when the rsync to '''mecflow1''' started had vanished before rsync got around to actually transferring that file.  ''(This is the most common cause for failure of this task)''.

If you see some other reason for the failure ''(and not code 23)'', please save a copy of the output before re-queuing.

== '''jdumpbuoy_goessst''' ==
''Added 02/19/2020''

If /prod/primary/cron/nesdis/v1.1/dumpbuoy_goessst/jdumpbuoy_goessst_XX fails due to code 22 returned from dumpjb, there is likely an outage of buoy data.  This job normally runs at 50 minutes after the hour and "dumps" buoy observations with valid time within the one hour window surrounding the top of the current hour.  Eg, the 16:50 run will dump buoy observations valid from 15:30 thru 16:30.

As of this writing, this job gets buoy data from bufr tanks:
  /lfs/h1/ops/prod/dcom/''YYYYMMDD''/b001/xx002
  /lfs/h1/ops/prod/dcom/''YYYYMMDD''/b001/xx003

If you want to rerun the job because you think the buoy outage was temporary and data for that hour has since been added to the above tank files, you can set the cycle manually using the ecflow editor, where you might add, for example, the following '''''if the run at 1650 failed''''':
  export cyc=16
either '''after''' or in place of:
  export cyc=`date -u +%%H`
Then hit submit for a one time run with the modified cyc setting.

'''''Otherwise''''', set the task to complete and ensure it is requeued for the next cycle.

== '''RTOFS''' ==

==='''jrtofs_global_analysis, jrtofs_global_forecast_step1 (any job calling rtofs_hycom executable)'''===
''Added 04/29/2020, updated 12/20/2021, updated on 07/14/2022 for WCOSS2''

''07/19/2022: Updated baclin/batrop setups for anal/incup.''


If rtofs_global_analysis fails with error such as: "error: neg. dp (m) ". This is most likely due to the model instability and can try to reduce the baclin time step to rerun.  Note the rtofs_global_forecast jobs read in a different parm file than the analysis job. <b>Note if the step1 job from the 06Z cycle (i.e., 06/rtofs/v#.#/jrtofs_global_forecast_step1) fails and is run with a reduced timestep, the step2 job from the 12Z cycle (i.e., 12/rtofs/v#.#/jrtofs_global_forecast_step2) also needs to run in this configuration with a longer wall clock.</b>

*<b>jrtofs_global_analysis uses parm/rtofs_glo.navy_0.08.anal.blkdat.input</b><br>
*<b>jrtofs_global_incup uses parm/rtofs_glo.navy_0.08.incup.blkdat.input</b><br>
*<b>jrtofs_global_forecast_step? use parm/rtofs_glo.navy_0.08.fcst.blkdat.input</b><br> 


Follow the instruction below to reduce the baclin time step and rerun the job:

1). cd /lfs/h1/ops/prod/packages/rtofs_glo.${current_version}/parm

2). cp -p rtofs_glo.navy_0.08.{anal or incup or fcst}.blkdat.input rtofs_glo.navy_0.08.{anal or incup or fcst}.blkdat.input.orig

3). update the baclin time step in rtofs_glo.navy_0.08.{anal or incup or fcst}.blkdat.input:

'''<u>for anal or incup</u>''' change the line:

  80.0    'baclin' = baroclinic time step (seconds), int. divisor of 86400
 6.6666667  'batrop' = barotropic time step (seconds), int. div. of baclin/2

to

  60.0      'baclin' = baroclinic time step (seconds), int. divisor of 86400
    6       'batrop' = barotropic time step (seconds), int. div. of baclin/2

'''<u>for fcst</u>''' change the line:

  60.0      'baclin' = baroclinic time step (seconds), int. divisor of 86400

to

  48.0      'baclin' = baroclinic time step (seconds), int. divisor of 86400

4). Run with increased the wall clock through '''Edit''' tab on '''EcFlow_UI'''. Update the walltime accordingly, then click submit on the top right corner.
  For analysis job, change from 80 minutes to 90 minutes.
  For forecast job, change from 120 minutes to 140 minutes.

Check timing for next rtofs run to see if it will need to be suspended due to increase in wall clock.  This will give the SOS/SPA time to change the parm file back to it's original state.

5). After the successful rerun, restore the original parm file:
cd /lfs/h1/ops/prod/packages/rtofs_glo.${current_version}/parm
cp -p rtofs_glo.navy_0.08.{anal or incup or fcst}.blkdat.input.orig rtofs_glo.navy_0.08.{anal or incup or fcst}.blkdat.input

== '''HRRRDAS''' ==
''Added 06/03/2020''

HRRR v4 Introduce of a storm-scale ensemble data assimilation component (HRRRDAS) for the HRRR. The CONUS HRRR is using a HRRR Data Assimilation System (HRRRDAS), a storm-scale (3km) ensemble data assimilation process in which 36 members are integrated for one hour, and ensemble Kalman Filter data assimilation is performed including direct reflectivity assimilation. The ensemble mean provides the initial conditions for the HRRR spin-up and analysis process.  The Alaska HRRR will continue to use initial conditions from the RAP.

==='''jhrrrdas_diag_???? job failed '''===

There are a "mean" and 36 members of jhrrrdas_diag jobs for each hour. 

*In case the jhrrrdas_diag job fails due to a missing member of nwges hrrrdasges/hrrrdas_d0?_$PDY${cycm1}00f01_mem00??, you can copy previous member data to the missing member data, save the working dir /lfs/f1/ops/prod/tmp/hrrr_hrrrdas_anl_para_??/mem00??, and then rerun.

*For example hrrrdas_diag_11_12 failed due to missing /lfs/h1/ops/prod/com/hrrr/v4.1/nwges/hrrrdasges/hrrrdas_d02_202006031100f01_mem00011 file - 

   cd /lfs/f1/ops/prod/tmp/
   mkdir hrrr_hrrrdas_anl_para_12.failed.$PDY 
   mv hrrr_hrrrdas_anl_para_12/mem0011 hrrr_hrrrdas_anl_para_12.failed.$PDY/
   cp /lfs/h1/ops/prod/com/hrrr/v4.1/nwges/hrrrdasgesxs/hrrrdas_d02_202006031100f01_mem0010  /lfs/h1/ops/prod/com/hrrr/v4.1/nwges/hrrrdasges/hrrrdas_d02_202006031100f01_mem0011
   rerun the failed job.

* If the jhrrrdas_diag job fails not due to a missing member of nwges data file, please find out the cause and call SPA oncall if needs.

==='''jhrrrdas_forecast_mem??_?? job failed during forecast'''===

There are 12 jhrrrdas_forecast jobs for 36 members and each job will process three members data. 

*If the jhrrrdas_forecast_mem??_?? job fails, please check the job logfile and identify which member fails. You can check the prefix header in job logfile, such as "HRRDAS_FCST_0023 ...". 

*In case the jhrrrdas_forecast job fails during the forecast due to missing a member wrfinput data, you can copy the previous member data to the overwrite initial conditions of current member /lfs/h1/ops/prod/com/hrrr/v4.1/hrrr.$PDY/hrrrdas/hrrr.t${cyc}z.wrfinput_d0?.mem00??, save the working dir /lfs/f1/ops/prod/tmp/hrrr_hrrrdas_fcst_para_??/mem00??, and then rerun the job.

*For example hrrrdas_forecast_mem22_24_12 failed during forecast due to missing /lfs/h1/ops/prod/com/hrrr/v4.1/hrrr.20200603/hrrrdas/hrrr.t12z.wrfinput_d01.mem0022 file - 

   cd /lfs/f1/ops/prod/tmp/
   mkdir hrrr_hrrrdas_anl_para_12.failed.$PDY 
   mv hrrr_hrrrdas_fcst_para_12/mem0022 hrrr_hrrrdas_fcst_para_12.failed.$PDY/
   cp /lfs/h1/ops/prod/com/hrrr/v4.1/hrrr.20200603/hrrrdas/hrrr.t12z.wrfinput_d01.mem0021 /lfs/h1/ops/prod/com/hrrr/v4.1/hrrr.20200603/hrrrdas/hrrr.t12z.wrfinput_d01.mem0022
   rerun the failed job.

* If the jhrrrdas_forecast job fails not due to missing a member wrfinput data as above example, please identify which member of hrrrdas_forecast fails and cause of failure, call SPA oncall if needed.

==='''In case many hrrrdas_diag jobs failed or hrrrdas_diag_mean or hrrrdas_enkf failed after rerun'''===
In case of hrrrdas_diag jobs or hrrrdas_diag_mean or hrrrdas_enkf job failed, rerun still failed after the previous instructions, then instead of waiting for investigation and resolution from developer, you can proceed to run the hrrrdas_forecast jobs skipping the diag and Enkf jobs/data but using the previous cycle initial condition data file by the following - 

for example, job 15z hrrrdas_diag_mean failed and rerun still failed. Since the hrrrdas_diag_mean job will hold the starting of rest of hrrrdas_diag_?? jobs and the rest of hrrrdas jobs, you can do the followings to skip the diag and Enkf jobs, and then run hrrrdas_forecast jobs - 

    navigate to the /prod/primary/12/hrrr/v4.1/15z/hrrrdas/forecast family in ecflow graph, 
    under "Variables" tab, set '''HRRRDAS_CONTINUE_FCST''' variable to '''YES''' 
    suspend /prod/primary/12/hrrr/v4.1/15z/hrrrdas family
    set /prod/primary/12/hrrr/v4.1/15z/hrrrdas/diag family/jobs to complete
    set /prod/primary/12/hrrr/v4.1/15z/hrrrdas/jhrrrdas_enkf_d01 to complete
    set /prod/primary/12/hrrr/v4.1/15z/hrrrdas/jhrrrdas_enkf_d02 to complete
    resume /prod/primary/12/hrrr/v4.1/15z/hrrrdas family and hrrrdas_forecast jobs should start to run
    once the hrrrdas_forecast jobs run complete, set '''HRRRDAS_CONTINUE_FCST''' variable to '''NO''' under hrrrdas/forecast family

=='''P-Surge'''==
''Added: July 29, 2020; Updated: Oct 07, 2020; Updated Jul. 29, 2022''<br>
''Please contact the SPAs if info here conflicts with what you see in psurge ecflow man pages.''

If psurge_nhctrk fails, kill psurge_slosh as well before attempting a rerun. '''''But, before rerunning see below...'''''

===If psurge or nwps_psurge_prep jobs fail for no apparent reason...===
''Added: Oct 07, 2020''<br>
* Check if a psurge_datachk job found a kill file.  For more info, see [[#NHC_may_try_to_cancel_the_run_themselves_by_submitting_a_.kill_file...|NHC may try to cancel the run themselves by submitting a .kill file...]]

===Canceling a P-Surge run===
====''If NHC asks us to cancel a P-Surge run...''====
# Suspend family /prod/primary/ondemand/psurge
# Kill any active tasks in family /prod/primary/ondemand/psurge/v2.10/psurge_01 ''(you can let jpsurge_cleanup continue if active)''
# Suspend '''''nwps''''' task /prod/primary/cron/nwps/v1.4/prep/psurge/jnwps_psurge_prep  '''(and kill it if already active)'''
# Force any remaining aborted or queued tasks in /prod/primary/ondemand/psurge/v2.10/psurge_01 complete
# After /prod/primary/ondemand/psurge/v2.10/psurge_01/ is complete:
#* Resume /prod/primary/ondemand/psurge/
#* Resume /prod/primary/cron/nwps/v1.4/prep/psurge/jnwps_psurge_prep  ''(and requeue if necessary)''
# If NHC plans to resubmit their request for that cycle, ensure that /prod/primary/ondemand/psurge/v2.10/jpsurge_datachk runs and picks up the new info. ''(This task only runs during certain time windows, so execute manually if needed)''

====''NHC may try to cancel the run themselves by submitting a .kill file...''====
If jpsurge_datachk finds a .kill file with today's date in /lfs/h1/ops/prod/dcom/nhc/atcf/zsurge, it will use the lsf bkill command to kill any other jobs with "psurge" in the name and then abort.  The jobs it tries to kill will be listed in the psurge_datachk job output file.
# Check if other /prod/primary/ondemand/psurge/v2.10/psurge_01 jobs snuck in through the cracks and kill if necessary.
# Then set the family complete.
# Requeue the aborted jpsurge_datachk task
# Requeue any psurge transfer or nwps_psurge_prep jobs that were killed for the same reason

==''' jrtdm_hourly_${CC} job failure '''==
''Added: Aug 12, 2020'', 
'' Updated May 01, 2024''

If the "rtdm_hourly job fails with error "current hourly bufr-d status file not available", please do following:
# Check if the /prod/primary/??/obsproc/v1.1/dump_monitor/??z/jobsproc_dump_monitor is running at that time, if it is running, wait for it complete; check if the following bufr_d file exists:
#: ''/lfs/h1/ops/prod/com/obsproc/v1.1/dump.$PDY/dump.t${CC}z.status.tm00.bufr_d
# If file is created, rerun the failed rtdm_hourly_${CC} job; 
# If file is not created or the dump_monitor job has already queued when the rtdm job fails, check if there is message in dump_monitor job output:
#:<code> CENTER DATA DUMP TIME OUTSIDE ALLOWABLE TIME WINDOW, NO DUMPS PRODUCED</code> 
<!-- Commenting out the suggestions to rerun dump_monitor with TIME_CHECK=NO and MIN=50.  Significantly delayed reruns add atypical counts to the stats, skewing the averages that will be used to flag high or low receipt counts for later dates  (DCS)
# If so, rerun the dump_monitor job as following:
#: ''edit the ecflow script to add line "export TIME_CHECK=NO",
#: ''if the current hour is not the same as the failed job cycle, add the line "export cyc=$CC" in ecflow script 
#: ''then rerun the dump_monitor job.
# Rerun the failed jrtdm_hourly_${CC} job: 
#: ''If the current minute is less than 35 (already in the next hour), then add the line "export MIN=50" in the ecflow script and run the job.
-->
#* If so, set the failed rtdm_hourly job complete.  We'd rather have no info for this cycle than have a delayed dump skew the 30-day avgs used to monitor counts for future dates.
#*:''(That's why dump_monitor has the time window check)''
#* If there was no warning for being outside the allowable time window, try a rerun of the dump_monitor job.  If this run creates the needed file, rerun the failed rtdm_hourly job.

==''' gefs_forecast job failure '''==
''Added: Dec 31, 2020''

In case of the "/prod/primary/??/gefs/v??.?/members/d0_16/p??/jgefs_forecast job fails with ''' numerical error ''', please do following:
* Do '''NOT''' do this if the failure is due to any hardware/system issue. (Please rerun with NO changes.)
# Under ecflow graph '''"Edit"''' tab, add ''' "export stochini=.false." '''.
# then click on '''"submit"''' button to rerun the /prod??/gefs/members/d0_16/p??/jgefs_forecast job.

Known numerical error messages are:
  FATAL from PE   109: NaN in input field of mpp_reproducing_sum(_2d), this indicates numerical instability

  forrtl: severe (154): array index out of bounds

  forrtl: severe (174): SIGSEGV, segmentation fault occurred

==''' OBSPROC '''==

===''' jobsproc_<font color=#808080>''<model>''</font>_dump wall clock exceeded '''===
'''''Including:
jobsproc_cdas_dump,
jobsproc_gdas_atmos_dump,
jobsproc_gfs_atmos_dump,
jobsproc_nam_dump,
jobsproc_nam_dump2,
jobsproc_rap_dump,
jobsproc_rap_dump_erly,
jobsproc_rap_dump_pcyc,
jobsproc_rtma_dump,
jobsproc_rtma_ru_dump,
jobsproc_urma_dump<br>
''Added Sep 08, 2023''

Go to the working directory for the failed job, eg:
 cd /lfs/f1/ops/prod/tmp/obsproc_nam_dump_06_tm05.80291012.cbqs01
In that directory you'll see output files ''(1.out, 2.out, 3.out, etc)'' for different "threads".
Some threads run the dumpjb utility for one or more types of of data. Some do nothing. Check if any output files indicate that the given thread did not complete.  Eg:
  clogin06 1168$ grep -l ^Starting [0-9]*.out | xargs grep -c ^Finished
  1.out:1
  2.out:1
  3.out:1
  4.out:0
  5.out:1
  7.out:1
  8.out:1
Note '''<font size=3><code>4.out:0</code></font>''' above indicating file 4.out does not include a line that starts with the word "Finished".  That means thread_4 did not complete.<br>
The subdirectory for thread_4 is job4, so check file '''<font size=3><code>job4/errfile</code></font>'''.  Go to the bottom of the appropriate errfile to see which bufr type/subtype was being processed when the job died.  Eg:
   ''<snip>''
  + 122.826s + chmod +x 255.030.sh
  + 122.828s + [ off '=' on ]
  + 122.828s + echo ' ===> W A R N I N G :  MPMD is OFF'
  + 122.828s + echo '      Will process each subtype serially'
  + 122.828s + 255.030.sh
  + 0.001s + cd /lfs/f1/ops/prod/tmp/obsproc_nam_dump_06_tm05.80291012.cbqs01/dumpjb.nid003530.20230908040014.243276/msonet/dird
  + 0.001s + 1> /lfs/f1/ops/prod/tmp/obsproc_nam_dump_06_tm05.80291012.cbqs01/dumpjb.nid003530.20230908040014.243276/msonet/dird/29_255.030.out 2>& 1
In this case dumpjb was working on bufr type 255 subtype 030 when the job died.  The output for the task was written to tmp file:<br>
/lfs/f1/ops/prod/tmp/obsproc_nam_dump_06_tm05.80291012.cbqs01/dumpjb.nid003530.20230908040014.243276/msonet/dird/29_255.030.out<br>
If that file had not been updated for some time before wallclock was hit, the last step in that process may have hung.  If that's the case try a rerun without that bufr type/subtype.<br>

'''In ecflow_ui''', go to the edit tab for the failed dump job and add the following:<br>
<font size=3><code>export SKIP_<font color=#BB60BB>''<TTTSSS>''</font>=YES      </code></font>  ''(...where <font color=#BB60BB><code><TTTSSS></code></font> reflects the 3-digit type and 3-digit subtype to skip)''<br>
'''before line''':<br>
<font size=3><code>$HOMEobsproc/jobs/JOBSPROC_<font color=#BB60BB>''<model>''</font>_DUMP</code></font><br>

In the example here, that would be:
    ''<snip>''
  export SKIP_255030=YES
  $HOMEobsproc/jobs/JOBSPROC_NAM_DUMP
    ''<snip>''
Then hit '''Submit''' for a one-time run with that setting.

==='''obsproc_rap_prep failure'''===

If an obsproc_rap_prep job fails and output contains a message:

  ##GBLEVENTS/GBLEVN10 - SIGMA OR HYBRID FILE 1 RETURNED FROM SIGIO_RRHEAD WITH R.C. -2 -STOP 71
or:
  ===> GFS FCST/ANAL INPUT IS NETCDF
     ''<...snip...>''
  forrtl: severe (64): input conversion error, unit -5, file Internal Formatted Read


it may have created a copy of a gfs or gdas file before that file was complete and sync'd across file systems.  This job uses a unique working directory so, to minimize delay, you can try an immediate rerun.  Then save a copy of the working directory from the failed run for later examination.

== '''PETSS failure''' ==
''Added 05/03/2023''
* If jpetss fails and you see no useful error information in the main job log file, go to the working directory and look for files error* that have size greater than 0.
** If the error files suggest a problem with data from CMC, try a rerun of upstream job jpetss_prewnd skipping CMC data.
*** To skip today's CMC data, rerun upstream job jpetss_prewnd as follows:
***# view the jpetss_prewnd script in the ecflow editor
***# add line: <br /><code>export COMINcmce=/dev/null</code><br />'''''above''''' the line where jobs/JPETSS_PREWIND is called, then...
***# hit the submit button.
***# After jpetss_prewnd completes, rerun jpetss
*** To skip CMC for an earlier date, do as above but for variable '''<code>COMINcmcem1</code>''' for yesterday (PDYm1) or '''<code>COMINcmcem2</code>''' for PDYm2, etc.


=='''CIP (Current Icing Product) '''==
===''' CIP analysis job failure '''===
* '''Check for problems with the input GOES data'''
*: In the output file, look for:
*: <code> Begin processing satellite (GOES-16) data:</code>
*:In that section, look for "ERROR:" messages.  ''(Do not be fooled by "SUCCESS:" messages that follow the ERROR messages!!)''<br>
*:Based on the ERROR messages and other info in that section, try to determine if one or all of the listed input files (''<font size=3><code>in_file = ...</code></font>'') might be corrupt.  
<!--*:One clue... If you see <font size=3><code>file_path = .../20000101/...</code></font> in this section, it is a sign that the corresponding input file is missing an internal time value.  ''(or t is set to -999)''-->
*:If any files are questionable, sudo to the file owner ''(likely dfprod)'' and rename them temporarily.  Rerun.  Then restore those dcom files to their original names.
* '''Check for problems with METAR data'''
*: In the output file look for 
*: <code>Begin processing metar CSV data:</code>
*:If you see errors due to missing METAR data, either wait if you think the data will soon be backfilled or set the job complete.
* '''Check for problems with input RAP data'''
*: In the output file look for:
*: <code> Begin process_wrf_rr_file </code>
*:and check for ERROR messages.  If rap file is missing, check if rap is running late.

You may find useful info in the log files in the working directory... but you'll also see error msgs and warnings that are not critical.

== '''DBNet Node Problem''' ==
''Added 03/03/2022, updated July 2022 for Cactus/Dogwood''

A persistent high CPU load on the primary DBNet node can cause job failures due to the lack of input data. These events usually trigger multiple Sev1 messages and require intervention by WCOSS support and the Dataflow team. If these jobs fail take the action listed:

Action: ''requeue''
  /prod/primary/cron/nesdis/vX.X/dumpbuoy_goessst/jdumpbuoy_goessst_XX 

Action: ''set complete''
  /prod/primary/XX/lmp/vX.X/XXz/00/*
  /prod/primary/XX/lmp/vX.X/XXz/15/*  
  /prod/primary/XX/lmp/vX.X/XXz/45/*  
  /prod/primary/XX/glmp/vX.X/XXz/00/*
  /prod/primary/XX/glmp/vX.X/XXz/15/*  
  /prod/primary/XX/glmp/vX.X/XXz/45/*  


Action: Rerun to completion if possible once data arrives, '''ONLY''' ''set complete'' as a last resort and with SPA involvement
  /prod/primary/XX/lmp/vX.X/XXz/30/*
  /prod/primary/XX/glmp/vX.X/XXz/30/*


=='''HAFS (the Hurricane Forecast Analysis System) '''==
===''' HFSA or HFSB forecast job failure '''===
'''Added May 19, 2023.  Updated 01/16/2024'''

If one of the coupled HAFS forecast jobs (forecast/jhafs_hfs[ab]_forecast_atm_ocn or jhafs_hfs[ab]_forecast_atm_ocn_wav) fails, then - 

1. please check the failed job output and logs in working directory first, if suspect it is related to system issue, please save the working directory first, then rerun the job first as following steps - 

* save the forecast working dir, for example, cp -rLp /lfs/f1/ops/prod/tmp/hfsa1_00_prod_v1.0.6/forecast /lfs/f1/ops/prod/tmp/hfsa1_00_prod_v1.0.6/forecast.failed  

* it will take ~6-10 mins to save the forecast working dir.

* rerun the failed jhafs_hfs[ab] forecast job

2. if rerun still fails or see some unexpected failures (which cannot be resolved easily and in time under operations), inform on-called SPA or email to SPA team for the failure. 

3. Here is the procedure to fallback to a uncoupled atmosphere standalone forecast job forecast/jhafs_hfs[ab]_forecast_atm : 

* save the forecast working dir, for example, cp -rLp /lfs/f1/ops/prod/tmp/hfsa1_00_prod_v1.0.6/forecast /lfs/f1/ops/prod/tmp/hfsa1_00_prod_v1.0.6/forecast.2ndfailed

* Suspend and kill all the hafs jobs under forecast and post families.

* Edit the corresponding storm'''''N'''''.conf and storm'''''N'''''.holdvars.txt in /lfs/h1/ops/prod/com/hafs/v1.0/hfs[ab].YYYYMMDD/CC/, set run_ocean=no, run_wave=no
* Reset Ecflow event prep/jhafs_ocn_prep:Ocean=clear and prep/jhafs_wav_prep:Wave=clear by right clicking on the ocean or wave event, then select "clear" to reset the event.
* Requeue the forecast and post family jobs (including unpost) and resume the workflow
4. '''''if the uncoupled atmosphere standalone forecast job from step 3 was attempted and failed''''', try uncoupled again with reduced time step:

* save the forecast working dir, for example, cp -rLp /lfs/f1/ops/prod/tmp/hfsa1_00_prod_v1.0.6/forecast /lfs/f1/ops/prod/tmp/hfsa1_00_prod_v1.0.6/forecast.uncoupled_failed

* Suspend and kill all the hafs jobs under forecast and post families.

* Edit the corresponding storm'''''N'''''.holdvars.txt in /lfs/h1/ops/prod/com/hafs/v1.0/hfs[ab].YYYYMMDD/CC/ again:
** set dt_atmos=60
** set ntrack=0,3
** set run_ocean=no  ''(should already be "no" from last run)''
** set run_wave=no   ''(should already be "no" from last run)''
* Confirm Ecflow events prep/jhafs_ocn_prep:Ocean=clear and prep/jhafs_wav_prep:Wave=clear are still clear.  If necessary, clear by right clicking on the ocean or wave event, then select "clear" to reset the event.
* Requeue the forecast and post family jobs (including unpost) and resume the workflow

===''' HFSA or HFSB COLDSTART process'''===
'''Added June 19, 2023'''

If want to run a cold start for a certain storm - 

1. set "force_cold_start=yes" in ecflow for both JHAFS_ATM_VI and JHAFS_WAV_PREP jobs

2. rerun the JHAFS_ATM_VI and JHAFS_WAV_PREP jobs

3. for the atm_vi job, there will be some message in the job logfile, such as "INFO: ...will warm-start from prior cycle's storm vortex". 

4. for the wav_prep job, there will be some message in the job logfile, such as "ww3_force_cold_start is yes and will generate restart.ww3".


==''' NHC Guidance '''==
===''' jnhc_guidance_gfs_grib_?? failure '''===
'''Added August 25, 2023'''
In the case of a failure of one of the /prod/primary/cron/nhcg/v4.1/jnhc_guidance_gfs_grib_?? jobs, check the output for:
   *** Grib unpack not needed, anupdatem completed
If found, the job can be set complete in a queued state. The error occurs when finding a grib file that was already processed by a storm??/jnhc_guidance job. 

Tracked by [http://www2.spa.ncep.noaa.gov/bugzilla/show_bug.cgi?id=1443 Bugzilla 1443 "FATAL error when processed GRIB files exist"]


=='''Transfers'''==
=== blacklisting a transfer node ===
See [[Transfers v2#Blacklisting a node]]

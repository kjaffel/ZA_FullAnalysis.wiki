## Serach for samples in cmsDAS:
`dasgoclient -query 'dataset dataset=/DYJetsToLL_M-50_*_13TeV-amcatnloFXFX-pythia8/RunII*NanoAODv5*/NANOAODSIM'`
[ DAS documentation guide](https://cms-http-group.web.cern.ch/cms-http-group/apidoc/das/current/ )
## Update your JER and JECDatabase 
Recommended to run bambooRun command with:``--onlyprepare``

or run ``checkCMSJMEDatabaseCaches --cachedir cacheJEC/``

You can also try to update manually by doing:
```
>>> import logging
>>> logging.basicConfig(level=logging.DEBUG)
>>> from CMSJMECalculators.jetdatabasecache import JetDatabaseCache
>>> jrdatabase = JetDatabaseCache("JRDatabase", service="https://api.github.com/repos", repository="cms-jet/JRDatabase", branch="master", 
>>> jrdatabase.getPayload("Summer20UL16_JRV3_DATA", "PtResolution", "AK4PFchs")
```
## IMPORTANT INFORMATION ABOUT PDF SETS
LHAPDF no longer bundles PDF set data in the package tarball.
- The sets are instead all stored online at: http://lhapdfsets.web.cern.ch/lhapdfsets/current/
and you should install those that you wish to use into : `/nfs/user/kjaffel/lhapdf-6.3.0-sl7_amd64_gcc73/share/LHAPDF`

- The downloadable PDF sets are packaged as tarballs, which must be expanded to be used. 
- The simplest way to do this is with the 'lhapdf' script, e.g. to install the CT10nlo PDF set:
  `lhapdf install CT10nlo`.
- The same effect can be achieved manually with, e.g.:
 `` wget http://lhapdfsets.web.cern.ch/lhapdfsets/current/CT10nlo.tar.gz -O- | tar xz -C /nfs/user/kjaffel/lhapdf-6.3.0-sl7_amd64_gcc73/share/LHAPDF``

## SCRAM for developers of CMSSW [all in here](https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideScram)
Running scram command, without any argument, will print the scram help about all the available commands. You do not need to learn all these commands, being a developer of a SCRAM-based project, you only need to know some basic scram commands. e.g. commands to

    - search SCRAM about available SCRAM-based project for a given architecture
    - create a developer area based on a given release where a developer can compile/build/test 
    - get help on different scram commands 
## PlotIt :
- Link : http://cp3-llbb.github.io/plotit/
##  MONTE CARLO PARTICLE NUMBERING SCHEME :
- Link : https://pdg.lbl.gov/2002/montecarlorpp.pdf
## cvfms very slow !!
- try ``srun --partition=cp3 --qos=cp3 --time=0-02:00:00 --pty bash``

## Replace with sed
``sed -i 's|root://xrootd-cms\..*\.it//|/storage/data/cms|g' *.txt``
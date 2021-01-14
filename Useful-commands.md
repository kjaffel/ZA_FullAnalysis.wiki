## Serach for samples in cmsDAS:
`dasgoclient -query 'dataset dataset=/DYJetsToLL_M-50_*_13TeV-amcatnloFXFX-pythia8/RunII*NanoAODv5*/NANOAODSIM'`
## Update your JER and JECDatabase 
`checkBambooCMSJetDatabaseCaches --cachedir cacheJEC/`
## IMPORTANT INFORMATION ABOUT PDF SETS
LHAPDF no longer bundles PDF set data in the package tarball.
- The sets are instead all stored online at: http://lhapdfsets.web.cern.ch/lhapdfsets/current/
and you should install those that you wish to use into : `/nfs/user/kjaffel/lhapdf-6.3.0-sl7_amd64_gcc73/share/LHAPDF`

- The downloadable PDF sets are packaged as tarballs, which must be expanded to be used. 
- The simplest way to do this is with the 'lhapdf' script, e.g. to install the CT10nlo PDF set:
  `lhapdf install CT10nlo`.
- The same effect can be achieved manually with, e.g.:
 `` wget http://lhapdfsets.web.cern.ch/lhapdfsets/current/CT10nlo.tar.gz -O- | tar xz -C /nfs/user/kjaffel/lhapdf-6.3.0-sl7_amd64_gcc73/share/LHAPDF``
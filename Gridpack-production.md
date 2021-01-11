# Gridpack Production : 
 The gridpack production depends on the following aspects:

   1.  Cards: A set of files that tells to MG what process to generate and different options.
   2.  MG distribution.
   3.  Script for launching the production. 

If one of these fails, everything fails. 
##  * Cards
 The set of cards are composed of:

   1.  XXX_proc_card_mg5.dat: Is where you declare the process that ou are interested in generate.
   2.  XXX_run_card.dat: Is where you define different variables that sets particular options on how MG runs and generate the process.
   3.  XXX_param_card.dat: Is where you set the different values of the parameters of the model as masses. 

XXX stands for the name of the production you are interested to give, that can be whatever string but should be the same in all the cards.

##  * Proc card
 In this card you can define multiparticles labels, you should import a model and finally you define the process or processes taht you are interested in generate with MG.  
```
#************************************************************
#*                     MadGraph5_aMC@NLO                    *
#*                                                          *
#*                *                       *                 *
#*                  *        * *        *                   *
#*                    * * * * 5 * * * *                     *
#*                  *        * *        *                   *
#*                *                       *                 *
#*                                                          *
#*                                                          *
#*         VERSION 2.2.3                 2015-02-10         *
#*                                                          *
#*    The MadGraph5_aMC@NLO Development Team - Find us at   *
#*    https://server06.fynu.ucl.ac.be/projects/madgraph     *
#*                                                          *
#************************************************************
#*                                                          *
#*               Command File for MadGraph5_aMC@NLO         *
#*                                                          *
#*     run as ./bin/mg5_aMC  filename                       *
#*                                                          *
#************************************************************
set group_subprocesses Auto
set ignore_six_quark_processes False
set loop_optimized_output True
set complex_mass_scheme False
import model sm
define p = g u c d s u~ c~ d~ s~
define j = g u c d s u~ c~ d~ s~
define l+ = e+ mu+
define l- = e- mu-
define vl = ve vm vt
define vl~ = ve~ vm~ vt~
import model 2HDM4MG5-may15
set group_subprocesses Auto
set ignore_six_quark_processes False
set gauge unitary
set complex_mass_scheme False
define l+ = e+ mu+
define l- = e- mu-
define p = g u c d s u~ c~ d~ s~
define j = g u c d s u~ c~ d~ s~
define vl = ve vm vt
define vl~ = ve~ vm~ vt~
generate p p > h3 z/h1, h3 > b b~, z > l+ l-
output HToZATo2L2B_300_100
```
- Check the [Link to OLD 2HDM cards](https://github.com/cms-sw/genproductions/tree/60013422c59c7c56c39441896f296cb371094777/bin/MadGraph5_aMCatNLO/cards/production/13TeV/higgs/HToZATo2L2B)
- Check the [Link to my 2HDM cards for full run 2 ]( https://github.com/kjaffel/ZAPrivateProduction/tree/master/PrivateProd_run2 )

be careful you need to keep an eye of discussion and report of known issues in centrally produced MC [here](https://twiki.cern.ch/twiki/bin/view/CMS/MCKnownIssues) 
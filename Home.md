# **Welcome to the ZA_FullAnalysis wiki!**
This page I am writing is just to remind myself of what I am/was working on at any given time during my Ph.D., to track useful information and hints, and possibly to help others who are encountering problems I have already solved. 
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
- Link to 2HDM cards: https://github.com/cms-sw/genproductions/tree/60013422c59c7c56c39441896f296cb371094777/bin/MadGraph5_aMCatNLO/cards/production/13TeV/higgs/HToZATo2L2B


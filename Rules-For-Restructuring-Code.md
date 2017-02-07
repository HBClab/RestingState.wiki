# Introduction
The re-writing will probably be done in phases to make the code more modular.Conceptually, we are starting with a novel and eventually we want to work towards a dictionary. There are a few guidelines we can follow to make this process easier/manageable.

# Guidelines
## #1: Functions
We are going to fit most the code into functions. The code as it stands does have some nice demarcations indicating when a certain process is occurring. For example, I pulled this from lines 222-232 in restingStatePreprocess.sh

    ###### FEAT registration correction ########################################
    echo "...Fixing FEAT registration QC images."

     #http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT/FAQ
       #ss: "How can I insert a custom registration into a FEAT analysis?"

    regDir=$preprocDir/reg

    #Remove all FEAT files (after backup), repopulate with proper files
    cp -r $regDir $preprocDir/regORIG
    rm -f $regDir/*

The original creators gave helpful headers such as this one, "FEAT registration correction", to know how the code is naturally split up. For the example in this wiki, we can call this function regFix(). 

After giving the function a name, the next step is to find what files are called into this block of code. Here is the full block of code with the names of files being called **bolded**

    ###### FEAT registration correction ########################################

    echo "...Fixing FEAT registration QC images."

      #http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT/FAQ
        #ss: "How can I **insert** a custom registration into a FEAT analysis?"

    regDir=$indir/${nuisancefeat}/reg

    #Remove all FEAT files (after backup), repopulate with proper files
    cp -r $regDir $indir/${nuisancefeat}/regORIG
    rm -rf $regDir
    
    ##Copy over appropriate reg directory from melodic.ica or preproc.feat processing
      #If Melodic was run, copy over that version of the registration, otherwise use the portion from preprocessing
      if [[ $melFlag == 1 ]]; then
        ##Melodic was used (-P 2)
          #Copy over "melodic" registration directory
        cp -r $indir/${melodicfeat}/reg $indir/${nuisancefeat}
      
      else
        ##Melodic was not used (-P 2a)
          #Copy over "preproc" registration directory
        cp -r $indir/${preprocfeat}/reg $indir/${nuisancefeat}      
      fi

    #Backup original design file
    cp $indir/${nuisancefeat}/design.fsf $indir/${nuisancefeat}/designORIG.fsf
